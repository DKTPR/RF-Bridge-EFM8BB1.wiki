If you successful sniffed RF data by command [0xB1](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/0xB1) you may be able to decode the signal and to define a [new protocol](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/Define-new-protocol-in-RF_Protocols.h) timing in [RF_Protocols.h](https://github.com/Portisch/RF-Bridge-EFM8BB1/blob/master/inc/RF_Protocols.h).  
  
#### Example:
##### Direction: EFM8BB1 -> host
Hex: `AA B1 04 03C0 01B8 0BC2 1C70 01011010101001010110101010100110011001011010101023 55`

| Data | Description |
| --- | --- |
| `0xAA` | uart sync init |
| `0xB1` | uart command |
| `0x04` | number of buckets |
| `0x03, 0xC0` | Bucket 0 length: 960µs |
| `0x01, 0xB8` | Bucket 1 length: 440µs |
| `0x0B, 0xC2` | Bucket 2 length: 3010µs |
| `0x1C, 0x70` | Bucket 3 length: 7280µs |
| `01011010101001010110101010100110011001011010101023` | RF data received (high/low nibbles denote buckets) |
| `0x55` | uart sync end |  
  
### Find the sync bucket
One of the sync buckets (longest bucket found) is everytime placed at the last nibble in the RF data received.
`0101101010100101011010101010011001100101101010102 ->3<-`  

### Find the second sync bucket
The second sync bucket is everytime located before or next to the [sync bucket](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/_new#find-the-sync-bucket).  

So it have to be one of this nibbles:  
`010110101010010101101010101001100110010110101010 ->2<- 3`  
or  
`->0<- 1011010101001010110101010100110011001011010101023`  
  
This is protocol dependent and can't be universal translated.  

At this case it would be:  
`010110101010010101101010101001100110010110101010 ->2<- 3`  
So the sync buckets are `23`.  
The rest of the RF data is the transmitted data.  

### Decode RF data
`010110101010010101101010101001100110010110101010`  
For this example each bit do have two buckets.  
`Bucket 0 length: 960µs` and `Bucket 1 length: 440µs`.  
If the protocol isn't inverted it can be decoded like this:  
Long high followed by a short low: bit 1  
Short high followed by a long low: bit 0  

As bucket 0 is longer than bucket 1 a `01` does mean bit 1, `10` does mean bit 0.  
```
RF data: 01 01 10 10 10 10 01 01 01 10 10 10 10 10 01 10 01 10 01 01 10 10 10 10
Binary:  1  1  0  0  0  0  1  1  1  0  0  0  0  0  1  0  1  0  1  1  0  0  0  0
```
So the result is 0xC382B0 (b110000111000001010110000), 24 bit of data.

### B1 to B0 helping tool
You may use this [BitBucketConverter](https://gist.github.com/gerardovf/15109405e8a53dd075bbe650d70fafc6) tool.  
[Here](https://github.com/Portisch/RF-Bridge-EFM8BB1/issues/31) you find some information.  
  
##### Or you try my forked version:  
[BitBucketConverter](https://gist.github.com/Portisch/6dd5d6d20465521d76538a2907ba5e55)  
This version is also drawing a scope of the sniffed data:  
![oscilloscope](https://github.com/Portisch/RF-Bridge-EFM8BB1/blob/master/doc/oscilloscope.png)