### 0xAB
This is the `learning failed` acknowledge from the previous activated [0xA9](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/0xA9) learning command.  
If no data got successfully decoded a timeout will happen after ~30s.  
  
#### Example:
##### Direction: EFM8BB1 -> host
Hex: `AA AB 55`

| Data | Description |
| --- | --- |
| `0xAA` | uart sync init |
| `0xAB` | uart command |
| `0x55` | uart sync end |