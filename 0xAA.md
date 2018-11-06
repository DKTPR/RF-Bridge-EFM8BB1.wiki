### 0xAA
This is the `learning ok` acknowledge with the learned data from the previous activated [0xA9](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/0xA9) learning command.  
If a decode was successful the data will be sent to the host.

#### Example of a received decoded protocol:
##### Direction: EFM8BB1 -> host
Hex: `AA AA 04 02 32 FA 80 55`

| Data | Description |
| --- | --- |
| `0xAA` | uart sync init |
| `0xAA` | uart command |
| `0x04` | data len |
| `0x02` | protocol index ([Seamaid_PAR_56_RGB](https://github.com/Portisch/RF-Bridge-EFM8BB1/blob/10b1a874edec343732de2812c5af7c3e68213085/inc/RF_Protocols.h#L133-L149)) |
| `0x32, 0xFA, 0x80` | 24 bit of data |
| `0x55` | uart sync end |