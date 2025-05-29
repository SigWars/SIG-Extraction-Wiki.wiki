| Field            | Type   | Description                                                                                                                                                                                                                                                                                                                                                 |
|------------------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **triggerType**  | int    | `0 - TELEPORT`, `1 - LOBBY`, `2 - EVENT`, `3 - EXTRACTION` |
| **name**         | string | Name of the trigger, used for markers and logs. |
| **isOpened**     | bool   | Automatically managed |
| **position**     | string | Position of the trigger in format `"x y z|yaw pitch roll"` |
| **collisionType**| int    | `0 - SQUARED`, `1 - SPHERICAL`, `2 - CYLINDRICAL` |
| **mins_radius**  | string | Minimum radius for `SQUARED` or `CYLINDRICAL` collision type, format: `"x y z"` |
| **maxs_height**  | string | Maximum height for `SQUARED` or `CYLINDRICAL` collision type, format: `"x y z"` |
| **radius**       | float  | Radius for `SPHERICAL` collision type. |
| **offset**       | int    | Used in the TELEPORT trigger: Teleport radius offset, used to calculate the distance to the destination position when a player is extracted and destinationPos = "". if the value is 300 the player will be teleported in a radius of 300 meters around the teleport where he entered the event. |
| **destinationPos** | string | If empty: Manager will automatically teleport to the correct positions based on all triggerType.<br>If triggerType is `TELEPORT:` not used.<br>If triggerType is `LOBBY` and not empty: Will put player inside the event on this position, otherwise will teleport player to event using InEventSpawnPoints.json.<br>If triggerType is `EVENT` and KillPlayerOnEnd is false: Will teleport player to this position on event end.<br>If triggerType is `EXTRACTION` and not empty: Will teleport player to this position on extract from event, or if empty will teleport player to a random position near the entrance trigger based on offset.<br>Value format: `"x y z|yaw pitch roll"` |
| **debugDraw**    | bool   | Draw trigger collision for debug purposes, only work using DayZDiag_x64.exe |

-- 

## Notes:
- **LOBBY and EVENT triggers must cover the entire area where the player can move.**
- **Triggers of the same type cannot overlap each other; their areas must not intersect.**

--

## Config Reference:

```json
{
    "AllTriggers": [
        {
            "triggerType": 0,
            "name": "NWAF",
            "isOpened": 0,
            "position": "3971.445068 350.437866 11446.758789|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "TISY",
            "isOpened": 0,
            "position": "740.246704 489.966248 13590.182617|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "BIATHLON",
            "isOpened": 0,
            "position": "589.119141 421.252869 11142.047852|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "RIGHT OF TISY",
            "isOpened": 0,
            "position": "4700.160156 176.979385 13301.813477|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "KAMENSK SUMER CAMP",
            "isOpened": 0,
            "position": "8533.027344 197.124893 13877.720703|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "NEAF kinda",
            "isOpened": 0,
            "position": "10821.395508 335.833191 12834.250000|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "DEVILS CASTLE",
            "isOpened": 0,
            "position": "6866.571289 383.407715 11614.920898|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "PRUD LAKE",
            "isOpened": 0,
            "position": "6573.754883 335.012115 9263.687500|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "ORVOLETZ",
            "isOpened": 0,
            "position": "11150.697266 126.341934 6991.593262|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "MOGILEVKA",
            "isOpened": 0,
            "position": "6821.322266 197.893372 4477.872559|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "BELAYA POLYANA LAKE",
            "isOpened": 0,
            "position": "13623.556641 13.368102 14131.619141|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "VYBOR",
            "isOpened": 0,
            "position": "3477.239990 290.302521 8544.502930|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 0,
            "name": "SUMMER CAMP WEST ZELENO",
            "isOpened": 0,
            "position": "1162.422363 144.901382 6488.931641|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 200,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 1",
            "isOpened": 0,
            "position": "10773.570313 475.782443 542.341309|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 2",
            "isOpened": 0,
            "position": "10639.072266 481.842255 557.798950|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 3",
            "isOpened": 0,
            "position": "7581.950195 106.946312 495.419128|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 4",
            "isOpened": 0,
            "position": "10989.396484 470.442780 438.380341|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 5",
            "isOpened": 0,
            "position": "11064.964844 468.842865 290.046539|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 6",
            "isOpened": 0,
            "position": "11069.116211 479.835480 151.128464|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 7",
            "isOpened": 0,
            "position": "10521.587891 473.842407 140.743103|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 8",
            "isOpened": 0,
            "position": "10552.823242 487.672363 340.625580|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 9",
            "isOpened": 0,
            "position": "10533.301758 511.843628 460.257965|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 10",
            "isOpened": 0,
            "position": "8079.814941 120.381409 268.901428|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 1,
            "name": "WaitingRoom 11",
            "isOpened": 0,
            "position": "8275.791992 92.163567 253.012436|0 0 0",
            "collisionType": 0,
            "mins_radius": "-25 -15 -25",
            "maxs_height": "25 15 25",
            "radius": 50.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 2,
            "name": "LAB",
            "isOpened": 0,
            "position": "10776.623047 429.180817 260.646271|0 0 0",
            "collisionType": 0,
            "mins_radius": "-200 -50 -200",
            "maxs_height": "200 50 200",
            "radius": 0.0,
            "offset": 60,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 3,
            "name": "Extractor From LAB 1",
            "isOpened": 0,
            "position": "10756.481445 435.849548 120.148331|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 3,
            "name": "Extractor From LAB 2",
            "isOpened": 0,
            "position": "10805.599609 435.823608 342.157196|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 3,
            "name": "Extractor From LAB 3",
            "isOpened": 0,
            "position": "10859.416016 429.111328 222.400040|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        },
        {
            "triggerType": 3,
            "name": "Extractor From LAB 4",
            "isOpened": 0,
            "position": "10696.078125 429.124420 249.069824|0 0 0",
            "collisionType": 0,
            "mins_radius": "-2 -2 -2",
            "maxs_height": "2 2 2",
            "radius": 0.0,
            "offset": 0,
            "destinationPos": "",
            "debugDraw": 0
        }
    ]
}