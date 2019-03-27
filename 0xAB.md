### 0xAB
This is the `learning ok` acknowledge with the learned data from the previous activated [0xA9](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/0xA9) learning command.  
If a decode was successful the data will be sent to the host.

#### Example of a received decoded protocol:
##### Direction: EFM8BB1 -> host
Hex: `AA AB 04 02 32 FA 80 55`

| Data | Description |
| --- | --- |
| `0xAA` | uart sync init |
| `0xAB` | uart command |
| `0x04` | data len |
| `0x02` | protocol index ([Seamaid_PAR_56_RGB](https://github.com/Portisch/RF-Bridge-EFM8BB1/blob/master/inc/RF_Protocols.h#L95-L104)) |
| `0x32, 0xFA, 0x80` | 24 bit of data |
| `0x55` | uart sync end |