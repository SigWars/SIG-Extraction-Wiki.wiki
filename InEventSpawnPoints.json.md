| Field      | Type   | Description                                                                                                   |
|------------|--------|---------------------------------------------------------------------------------------------------------------|
| **Name**   | string | Name of the spawn position, Name showed in marker.                                                                                  |
| **position** | string | Position in the format `"x y z|yaw pitch roll"`.                                                            |
| **inUse**  | bool   | Whether the spawn position is currently in use. *(Don't worry about this, the manager will always handle it.)* |



## Config Reference:

```json
{
    "m_SpawnPositions": [
        {
            "Name": "Extractor From LAB 1",
            "position": "10723.059570 434.612152 186.528351|96.920700 0.000000 0.000000",
            "inUse": 0
        },
        {
            "Name": "Extractor From LAB 2",
            "position": "10704.385742 433.203461 317.229736|-170.294495 0.000000 0.000000>",
            "inUse": 0
        },
        {
            "Name": "Extractor From LAB 3",
            "position": "10721.412109 437.285156 196.221085|38.692242 0.000000 0.000000",
            "inUse": 0
        }
    ]
}