| Field                        | Type           | Description                                                                                                                                                                                                                                   |
|------------------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **DebugLevel**               | int            | Level of Debug `(1 to 3)`.                                                                                                                                                                               |
| **MinPlayersInServer**       | int            | Minimum number of players in server to start an event.                                                                                                                                                  |
| **ServerInitWaitTime**       | int   | Time (in seconds) the server waits after starting before opening the first event.                                                                                |
| **IntervalbeetwenEvents**    | int   | Interval (in seconds) between events.                                                                                                                            |
| **EntraceTeleportTime**      | int   | Time (in seconds) the entrance teleport takes to teleport the player into the event.                                                                             |
| **TimeToCloseTeleports**     | int   | Time (in seconds) until the entrance teleport closes.                                                                                                            |
| **LobbyEventStartTime**      | int   | Waiting time (in seconds) in the lobby after closing the entrance teleport. Countdown to event start.                                                            |
| **EventDurationTime**        | int   | Duration (in seconds) of the event.                                                                                                                              |
| **MaxPlayerPerEvent**        | int            | Maximum number of players in the event. When this value is reached, the event starts immediately without waiting for the teleport closing countdown.              |
| **ExtractionOpenTime**       | int   | Time (in seconds) when extractions will open. Example: If EventDurationTime = 60 and ExtractionOpenTime = 45, extractions open after 15 seconds.                 |
| **ExtractionTeleportTime**   | int   | Time (in seconds) the extraction takes to teleport the player.                                                                                                   |
| **CreateExtractionMarker**   | int            | `0 - Disable`, `1 - 2D Marker`, `2 - 3D Marker`.                                                                                                                |
| **CreateTeleportsMarker**    | int            | `0 - Disable`, `1 - 2D Marker`, `2 - 3D Marker`.                                                                                                                         |
| **CardModel**                | string         | Name of the card/entity required for the entrance teleport.                                                                                                      |
| **ReturnCardOnLeaveLobby**   | bool           | If true, returns the card to the player when leaving the lobby. If false, does not return the card.                                                              |
| **KillPlayerOnEnd**          | bool           | If true, kills the player at the end of the event or if a cheater and not in event. If false, teleports player near entrance.                                    |
| **CustomTeleportPosition**   | string         | If `KillPlayerOnEnd` is false: Teleports player to this position at event end or if cheater and not in event. Format: `"x y z|yaw pitch roll"`                     |
| **NotifyOnOpened**           | bool           | If true, notifies all players when the event is opened.                                                                                                          |
| **NotifyOnExtractionSpawn**  | bool           | If true, notifies players inside the event when extraction is opened.                                                                                            |
| **TimeToStartBlackScreen**   | int   | When the teleport countdown reaches this value (in seconds), the player will see a black screen.                                                                 |
| **EnablePlayerCounter**      | bool           | Enables the player counter in the event.                                                                                                                         |
| **AdminsList**               | TStringArray   | List of admins who can enter in event anytime. Add you steam to not be killed by `KillPlayerOnEnd`                                                                                           |

## Config Reference:

```json
{
    "DebugLevel": 5,
    "MinPlayersInServer": 1,
    "ServerInitWaitTime": 10,
    "IntervalbeetwenEvents": 10,
    "EntraceTeleportTime": 10,
    "TimeToCloseTeleports": 60,
    "LobbyEventStartTime": 10,
    "EventDurationTime": 60,
    "MaxPlayerPerEvent": 10,
    "ExtractionOpenTime": 45,
    "ExtractionTeleportTime": 10,
    "CreateExtractionMarker": 2,
    "CreateTeleportsMarker": 1,
    "CardModel": "PunchedCard",
    "ReturnCardOnLeaveLobby": 0,
    "KillPlayerOnEnd": 0,
    "CustomTeleportPosition": "3713.081299 402.562042 5987.016602|-67.769028 0.000000 -0.000000",
    "NotifyOnOpened": 1,
    "NotifyOnExtractionSpawn": 1,
    "TimeToStartBlackScreen": 1,
    "EnablePlayerCounter": 1,
    "AdminsList": [
        "STEAMID",
        "STEAMID2"
    ]
}
