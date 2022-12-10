
![image](https://user-images.githubusercontent.com/113414009/206627360-357f5032-f7e3-4d74-b9c8-7e3799bd5731.png)  

Each of these five channels contains several signals, and all these signals in each channel have the
prefix as follows:
 * AW for signals on the Write Address channel  
* AR for signals on the Read Address channel
*  W for signals on the Write Data channel
*  R for signals on the Read Data channel
*  B for signals on the Write Response channel
* B stands for buffered, because the response from the subordinate happens after all writes have completed.  
* Each channel is unidirectional, so a separate Write Response channel is needed to pass responses back to the manager. However, there is no need for a Read Response channel, because a read response is passed as part of the Read Data channel. 

**Write Operation**  
* The manager sends an address on the Write Address (AW) channel and transfers data on the
Write Data (W) channel to the subordinate.  
* The subordinate writes the received data to the specified address. Once the subordinate
has completed the write operation, it responds with a message to the manager on the Write
Response (B) channel  

In write address(AW),we have
* awburst [1:0]
* awaddr [31:0],
* awlen[3:0]-number of transfers,max 16.
* awsize[2:0]-number of bytes per transfer,max 2^7 * 8
* awready,comes from subordinate
* avalid ,given by manager
* awcache[3:0],  
* awid[x:0],write transfer id  
* awprot[2:0],     
   
**awburst [1:0]** 
    
* AxBURST[1:0] describes the burst type of the transaction: fixed, incrementing, or wrapping.  
The following table shows the different properties of these burst types:

|**Value**|**Burst type**|**Usage notes**|**Length(number of transfers)**|**Alignment**| 
|-----|----|----|----|-----|  
|0x00 | FIXED| Reads the same address repeatedly. Useful for FIFO s.| 1-16 |Fixed byte lanes only defined by start address and size.|
0x01|INCR |Incrementing burst.  The subordinate increments the address for each transfer in the burst from the address for the previous transfer.  The incremental value depends on the size of the transfer, as defined by the AxSIZE attribute.  Useful for block transfers.|AXI3: 1-16 ,AXI4: 1-256|Unaligned transfers are supported.|
0x10|WRAP |Wrapping burst.  Similar to an incrementing burst, except that if an upper address limitis reached, the address wraps around to lower address.  Commonly used for cache line accesses.|2, 4, 8, or 16  |The start address must be aligned to the transfer size.
0x11 |RESERVED |Not for use.
  

**Burst operation**  
**Example 1:**
Here awburst= 2'b10  
when the burst boundary is reached the address starts again from the wrap_boundary.      
let awaddr =0x04 then it becomes our starting address ,awlen=4'b0011,awsize=3'b010  
then    
``` 
burst_length=awlen + 1 --> 3+1=4  
wrap_boundary=int(lower_boundary/(no_of_bytes*burst_length)) *(no_of_bytes*burst_length)  
here   
WB=int(4/(2*4))*(2*4) -->int(0.5) * 8 = 0  
max_addr=WB+(no_of_bytes*burst_length) --> 0+(2*4)=8
```
Our write operation should be of four transfers with 2 bytes per transfer within address range of (4,8),   
Each transfer happens with it's own address calculatd by formula `lower_boundary + (N-1)*no_of_bytes`, where N is no. of transfer means   
for first transfer happens with address ,  --> 4+0*2 = 4,    
second transfer --> 4+(2-1)*2=6,  
third transfer --> 4+(3-1)*2=8, as this is upper_boundary it will wrap back to wrap_boundary i.e,0 & increment by no. of bytes i.e,2.  
fourth transfer --> 0+2=2   

now, the addresses in which transfer takes place are 4,6,0,2.  

**Example 2:**

AxADDR = 0x38,  AxLEN = 3, AxSIZE = 2, AxBURST = 3

Start_Address   = 0x38
Burst_Length    = 4
Number_Bytes  = 4

Wrap_Boundary = (INT(Start_Address/(Number_Bytes×Burst_Length)))×(Number_Bytes×Burst_Length)
= (0x38/(4×4)) x (4×4)
= 0x30

Address_N = Wrap_Boundary + (Number_Bytes × Burst_Length)
= 0x30 + (4 x 4)
= 0x40

As Burst_Length is 4, Burst consists of 4 Address,
Address_0
Address_1
Address_2
Address_3

Condition, If the Address_n == 0x34, Address_n = wrap_boundary = 0x30

Address_0 = 0x38
Address_1 = Address_0 + Number_Bytes = 0x38 + 0x4 = 0x3C
Address_2 = Address_1 + Number_Bytes = 0x3C + 0x4 = 0x40

As per condition, Address_2 == 0x40, so Address_2 = 0x30

Address_3 = Address_2 + Number_Bytes = 0x30 + 0x4 = 0x34

Therefore, ADDRESSES are 0x38, 0x3C, 0x30, 0x34.
   
  
**Note**  
* burst_length=awlen+1     
  
**awaddr[31:0]**  
It is the address location at which the operation should be performed.    
**awlen**  
It is of 4 bit wide in AXI3 an 8 bit wide in AXI4.Used to describe number of transfers in a transaction. if awlen = n,then `n +1 ` transfers are to be done.   
**awsize[2:0]**    
Represents the number of bytes per transfer in a transaction. if awsize = n then 2^n bytes can be transferred in a transfer.  
**awvalid**  
Represents the period in which the manager wants to send the data.  
**awready**    
A response signal from subordinate ,tells that it is ready to take the data.   
**awprot**  
|**AxPROT**|**Value**|**Function**|  
|------|-----|---------|
[0]|0 |Unprivileged access
| |1 |Privileged access
[1] |0 |Secure access
| |1 |Non-secure access
[2] |0 |Data access
| |1 |Instruction access   

**awcache**   

|**ARCACHE[3:0]**|** AWCACHE[3:0]**|** Memory type**|     
|------|-----|---------|
0000 |0000 |Device Non-bufferable
0001 |0001| Device Bufferable
0010| 0010 |Normal Non-cacheable Non-bufferable
0011| 0011| Normal Non-cacheable Bufferable
1010 |0110 |Write-through No-allocate
1110 (0110) |0110 |Write-through Read-allocate
1010 |1110 (1010) |Write-through Write-allocate
1110 |1110 |Write-through Read and Write-allocate
1011 |0111 |Write-back No-allocate
1111 (0111) |0111 |Write-back Read-allocate
1011 |1111 (1011)| Write-back Write-allocate
1111 |1111| Write-back Read and Write-allocate  

  

 

  


