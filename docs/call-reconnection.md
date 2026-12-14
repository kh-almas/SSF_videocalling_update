# Reconnection, Lobby controls and redirects for private meetings

## What we fixed

- A dropped connection could block the same account from rejoining. The server now checks whether the previous connection is still active.
- We removed the separate 15-second page-loading limit. The server checks when it receives the room request.
- A second account using the same browser could inherit lobby approval or presenter rights. Both checks now use the signed-in account.
- A presenter switching browsers could get stuck in the lobby with nobody to admit them. The server now restores the role before checking the lobby.
- We restored the **Lobby** switch above **Volume bar** in **Settings → Room**. The meeting now keeps one setting for all presenters.
- Leaving a private meeting used to open the main admin login. The default redirect now opens the login page for the meeting the user just left.

## Final behavior

### Where users go after leaving or disconnecting

| Situation | Result |
| --- | --- |
| Participant clicks **Leave** | The participant sees the current meeting’s login page. |
| Presenter clicks **Leave** | The presenter sees the current meeting’s login page. |
| Presenter selects **End for everyone** | Everyone, including the presenter, sees that meeting’s login page. |
| User moves from meeting A to B and leaves B | The login page opens for meeting B. |
| Same browser requests recovery before 45 seconds | The user rejoins the same active meeting automatically. |
| Same browser requests recovery at or after 45 seconds | The user must log in again on that meeting’s login page. |
| User manually reopens the original link after leaving | Existing login rules apply. A valid login in the same tab can still allow automatic entry. |

For meeting `meeting123`, **Leave** opens `/login?room=meeting123`. Signing in returns the user to that room. The redirect preserves the existing authentication, one-device, reconnection, lobby and presenter rules.

### Reopening the same meeting link after a network drop

These rules apply to someone who was already admitted and is returning to the **same active meeting**.

| When the user returns | Fresh login? | Previously approved participant | Original or manually promoted presenter |
| --- | --- | --- | --- |
| Same browser profile, before 45 seconds | No | Rejoins automatically | Rejoins as presenter and skips the lobby |
| Same browser profile, at or after 45 seconds | Yes, even with a valid old token | Keeps prior lobby approval after login | Returns as presenter and skips the lobby |
| Different browser or device, at any time after the drop | Yes, without waiting 45 seconds | **Lobby ON** requires approval unless already approved there. **Lobby OFF** allows direct entry. | Returns as presenter and skips the lobby |

The same browser profile can use a new tab or a different network. The server counts **45 seconds from its last confirmed contact** with the browser. A request received at 44 seconds gets up to 45 seconds to finish loading. A new request at 45 seconds requires login.

### One account, one active call

| Situation | Result |
| --- | --- |
| Two devices try to join at once | Only one connection can join, even across different rooms. |
| The previous connection is still registered | The server waits up to 3 seconds for a reply. A reply blocks the new connection. Otherwise, the server disconnects the old one first. A slow active device can miss this check. |
| The user joins meeting B after dropping from A | Automatic recovery for A stops. Meeting B applies its own lobby and presenter rules. |
| The user leaves intentionally, logs out, is removed or is banned | Automatic recovery stops. |

### How the Lobby switch works

Only original and manually promoted presenters can see and use the switch in the main meeting. With the current settings (`SHOW_LOBBY=true` and `ROOM_LOBBY=true`), each new meeting starts with **Lobby ON**.

| Situation | Result |
| --- | --- |
| Lobby ON | New participants wait for approval. Presenters and previously approved participants skip the lobby. |
| Someone is waiting | The switch is disabled for all presenters. No one is admitted automatically. |
| The last request is approved, rejected or withdrawn | The switch becomes available again. Rejected participants stay outside the call. |
| Lobby OFF | Signed-in participants join directly and receive the same approval as manually admitted participants. |
| Lobby turns back ON | Everyone already inside stays in the call and keeps their approval, including anyone who joined while Lobby was OFF. |
| A presenter changes the setting | All presenters see the change. Reconnecting, switching devices or promoting another presenter preserves the setting. |
| The meeting ends | The next meeting starts with Lobby ON, even if it uses the same URL. |

Changing Lobby leaves the 45-second login rule, one-device restriction and room password requirements unchanged.

### Lobby and presenter permissions

- **Lobby approval** belongs to the account, browser profile and meeting. A different account on the same browser needs its own approval when Lobby is ON.
- **Presenter rights** belong to the account and meeting. They survive the login deadline. A returning presenter can approve waiting participants.
- **Manual removal** stays in effect until the account is promoted again. The existing server action handles removal. No removal button was added.
- **Meeting end** clears permissions. A new meeting using the same URL starts fresh. If everyone disconnects, the server keeps the empty room only while recovery is pending.

## What changed in the code

| File | Changes |
| --- | --- |
| [app/src/Server.js](../app/src/Server.js) | Bound recovery to the account, browser cookie and meeting. Added connection checks, the login deadline and one-time recovery tickets. Applied the rules to both room URL formats and the socket join. Stored lobby approvals and presenter roles separately. Blocks Lobby changes while requests are pending and saves approvals for direct entry. The `/newroom` route now forwards a valid room ID to `/login` and keeps the main login as the fallback. |
| [app/src/Room.js](../app/src/Room.js) | Releases disconnected participants’ media while keeping the room available for recovery. Stores the meeting’s Lobby setting and counts only pending requests. |
| [public/js/Rules.js](../public/js/Rules.js#L252) | Shows the Lobby switch only to presenters in the main meeting. |
| [public/js/Room.js](../public/js/Room.js) | Answers connection checks, retries when the network returns and checks recovery before redirecting to login. Restores the participant’s identity and microphone and camera settings. Sends switch changes and displays the server-confirmed setting. Passes the current room ID to `/newroom` on exit and preserves custom redirects. |
| [public/js/Login.js](../public/js/Login.js) | Clears stale credentials when a fresh login is required and returns the user to the requested room after login. |
| [public/js/RoomClient.js](../public/js/RoomClient.js) | Reopens the room without putting the login token or room password in the URL. Waits for admission and media setup before showing “Back online”. Restores the Lobby setting and waiting list on join or promotion. |

**Unchanged during automatic recovery** — The server keeps prior room-password approval and skips a new database access check. A password change or account deactivation during the drop may therefore go unnoticed.

## Verification

- 50 reconnect and lobby simulations and 28 presenter simulations passed.
- All 29 additional Lobby switch checks passed, covering 19 server scenarios and 10 simulated interface scenarios.
- Redirect simulations passed for participant and presenter exits, ending the meeting for everyone, signing back into the same room, custom redirects and recovery at 44.999 and 45 seconds.
- 77 of 78 project tests passed with the current configuration. All 78 passed with the default JWT key expected by the [token test](../tests/test-ServerAPI.js#L214-L230).
- Network changes were simulated. Live device testing and production deployment were outside this work.
