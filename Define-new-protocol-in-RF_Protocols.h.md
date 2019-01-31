Let's take the example from [decode 0xB1 sniffed data](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/Decode-0xB1-sniffed-data).  

These are the Parameters needed to be defined:
```C
typedef struct PROTOCOL_DATA_UINT8_T
{
	// pointer to array of uint8_t elements
	SI_VARIABLE_SEGMENT_POINTER(dat, uint8_t, SI_SEG_CODE);
	// size of the array
	uint8_t size;
} PROTOCOL_DATA_UINT8_T;

typedef struct PROTOCOL_DATA_UINT16_T
{
	// pointer to array of uint16_t elements
	SI_VARIABLE_SEGMENT_POINTER(dat, uint16_t, SI_SEG_CODE);
	// size of the array
	uint8_t size;
} PROTOCOL_DATA_UINT16_T;

typedef struct BUCKET_PROTOCOL_DATA
{
	// array and array size of buckets
	PROTOCOL_DATA_UINT16_T pulses;
	// array and array size of start buckets
	PROTOCOL_DATA_UINT8_T start;
	// array and array size of bit 0 buckets
	PROTOCOL_DATA_UINT8_T bit0;
	// array and array size of bit 1 buckets
	PROTOCOL_DATA_UINT8_T bit1;
	// bit count for this protocol
	uint8_t bit_count;
	// protocol with inverse pulses
	uint8_t inverse;
} BUCKET_PROTOCOL_DATA;

/*
 * New protocol description
 */
#define new_protocol

SI_SEGMENT_VARIABLE(PROTOCOL_PULSES(new_protocol)[], static uint16_t, SI_SEG_CODE) = { };
SI_SEGMENT_VARIABLE(PROTOCOL_START(new_protocol)[], static uint8_t, SI_SEG_CODE) = { };
SI_SEGMENT_VARIABLE(PROTOCOL_BIT0(new_protocol)[], static uint8_t, SI_SEG_CODE) = { };
SI_SEGMENT_VARIABLE(PROTOCOL_BIT1(new_protocol)[], static uint8_t, SI_SEG_CODE) = { };
```

### Find the pulse time
First the pulse time needs to be found.  
We do have these 4 buckets from this sniffed data:  
Hex: `AA B1 04 017C 046A 0BCC 2378 3818190908181908190909090908190819081818190909091A 55`  
```
Bucket 0 length: 380µs
Bucket 1 length: 1130µs
Bucket 2 length: 3020µs
Bucket 3 length: 9080µs
```  
So you are able to insert these values in the `PROTOCOL_PULSES` array:  
```C
SI_SEGMENT_VARIABLE(PROTOCOL_PULSES(new_protocol)[], static uint16_t, SI_SEG_CODE) = { 380, 1130, 3020, 9080 };`
```
### SYNC
Find the sync bucket like this [example](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/Decode-0xB1-sniffed-data#the-sync-bucket):  
`A3`  
`[A] & 0x07 == 2`: So first sync bucket is number 2 (high)  
`[3] & 0x07 == 3`: So second sync bucket is number 3 (low)  
  
So you are able to insert these values in the `PROTOCOL_START` array:  
```C
SI_SEGMENT_VARIABLE(PROTOCOL_START(new_protocol)[], static uint8_t, SI_SEG_CODE) = { 2, 3 };`  
```
### BIT0
As a bit 0 is high `Bucket 0 length: 380µs` followed by low `Bucket 1 length: 1130µs` the result will be: 
```C
SI_SEGMENT_VARIABLE(PROTOCOL_BIT0(new_protocol)[], static uint8_t, SI_SEG_CODE) = { 0, 1 };
```

### BIT1
As a bit 1 is high `Bucket 1 length: 1130µs` followed by low `Bucket 0 length: 380µs` the result will be: 
```C
SI_SEGMENT_VARIABLE(PROTOCOL_BIT1(new_protocol)[], static uint8_t, SI_SEG_CODE) = { 1, 0 };
``` 

### BIT_COUNT
By the [decoded data](https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/Decode-0xB1-sniffed-data#decode-rf-data) the bit count would be 24 bits.   
This may vary by the used protocol.  

### INVERSE
With this boolean you are able to invert the RF signal.  
A not inverted signal is defined by a high bucket followed by a low bucket.  
A inverted signal is defined by a low bucket followed by a high bucket.  
Default:  
```C
INVERSE = false
```  
  
### Combine everything to the protcol array:  
Below the single protocols there is a array where you have to add the new protocol data.  
```C
SI_SEGMENT_VARIABLE(PROTOCOL_DATA[], static struct BUCKET_PROTOCOL_DATA, SI_SEG_CODE)
```   
Just add at the end of the array the new data and complete it with the bit count and "inverse" parameter:  
```C
		/*
		 * New protocol description
		 */
		{
			{ &PROTOCOL_PULSES(new_protocol), ARRAY_LENGTH(PROTOCOL_PULSES(new_protocol)) },
			{ &PROTOCOL_START(new_protocol), ARRAY_LENGTH(PROTOCOL_START(new_protocol)) },
			{ &PROTOCOL_BIT0(new_protocol), ARRAY_LENGTH(PROTOCOL_BIT0(new_protocol)) },
			{ &PROTOCOL_BIT1(new_protocol), ARRAY_LENGTH(PROTOCOL_BIT1(new_protocol)) },
			24,
			false
		}
```