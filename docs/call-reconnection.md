# Rejoining a private meeting after network loss

## What we fixed

- A dropped connection could block the same account from rejoining. The server now checks whether the previous connection is still active.
- A 15-second page-loading limit could force an early login. The server now checks when it receives the room request.
- A second account using the same browser could inherit lobby approval or presenter rights. Both checks now use the signed-in account.
- A presenter switching browsers could get stuck in the lobby with nobody to admit them. The server now restores the role before checking the lobby.

## Final behavior

### Reopening the same meeting link

These rules apply to someone who was already admitted and is returning to the **same active meeting**.

| When the user returns | Fresh login? | Previously approved participant | Original or manually promoted presenter |
| --- | --- | --- | --- |
| Same browser profile, before 45 seconds | No | Rejoins automatically | Rejoins as presenter and skips the lobby |
| Same browser profile, at or after 45 seconds | Yes, even with a valid old token | Keeps prior lobby approval after login | Returns as presenter and skips the lobby |
| Different browser or device, at any time after the drop | Yes, without waiting 45 seconds | Needs approval in the new browser unless already approved there | Returns as presenter and skips the lobby |

The same browser profile can use a new tab or a different network. The server counts **45 seconds from its last confirmed contact** with the browser. A request received at 44 seconds gets up to 45 seconds to finish loading. A new request at 45 seconds requires login.

### One account, one active call

| Situation | Result |
| --- | --- |
| Two devices try to join at once | Only one connection can join, even across different rooms. |
| The previous connection is still registered | The server waits up to 3 seconds for a reply. A reply blocks the new connection. Otherwise, the server disconnects the old one first. A slow active device can miss this check. |
| The user joins meeting B after dropping from A | Automatic recovery for A stops. Meeting B applies its own lobby and presenter rules. |
| The user leaves intentionally, logs out, is removed or is banned | Automatic recovery stops. |

### Lobby and presenter permissions

- **Lobby approval** belongs to the account, browser profile and meeting. A different account on the same browser needs its own approval.
- **Presenter rights** belong to the account and meeting. They survive the login deadline. A returning presenter can approve waiting participants.
- **Removing presenter rights** returns the account to participant status until someone promotes it again. The server supports removal. The interface has no removal button.
- **Meeting end** clears permissions. A new meeting using the same URL starts fresh. If everyone disconnects, the server keeps the empty room only while recovery is pending.

## What changed in the code

| File | Changes |
| --- | --- |
| [app/src/Server.js](../app/src/Server.js) | Checks the account, browser cookie and meeting before issuing a one-time recovery ticket. Enforces the login deadline on `/join/<room>`, `/join?room=<room>` and the socket join. Checks for duplicate connections and stores lobby approvals and presenter roles separately. |
| [app/src/Room.js](../app/src/Room.js#L501-L513) | Releases disconnected participants’ media while keeping the room available for recovery. |
| [public/js/Room.js](../public/js/Room.js) | Answers connection checks, retries when the network returns and checks recovery before redirecting to login. Restores the participant’s identity and microphone and camera settings. |
| [public/js/Login.js](../public/js/Login.js) | Clears stale credentials when a fresh login is required and returns the user to the requested room after login. |
| [public/js/RoomClient.js](../public/js/RoomClient.js) | Reopens the room without putting the login token or room password in the URL. Waits for admission and media setup before showing “Back online”. |

During automatic recovery, the server keeps prior room-password approval and skips a new database access check. A password change or account deactivation during the drop may therefore go unnoticed.

## Verification

- 50 reconnect and lobby simulations and 28 presenter simulations passed.
- 77 of 78 project tests passed with the current configuration. All 78 passed with the default JWT key expected by the [token test](../tests/test-ServerAPI.js#L214-L230).
- Network changes were simulated. No live device test or production deployment was performed.
