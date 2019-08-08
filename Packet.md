# **Endianness: Little**

# **Packet version:⑥**
name | type | start | size | description
-----|------|-------|------|---------------
version | uint8_t | 0 | 1 | PayloadID/Protocol version. Most significant 4 bits hold the Payload ID. Least significant 4 bits hold the packet version (6).
epochdays | uint16_t | 1 | 2 | Number of days from Unix Epoch to GEC Epoch (August 1st, 2019)
yikes | uint8_t | 3 | 1 | Error code bits- see [table below](#yikes-bits)
seq | uint16_t | 4 | 2 | Sequence ID- 0 on boot, increments each packet
time | uint32_t | 6 | 4 | GPS time, seconds since GEC Epoch (August 1st, 2019)
lat | uint32_t | 10 | 4 | GPS latitude, see [note](#gps-location)
lon | uint32_t | 14 | 4 | GPS longitude, see [note](#gps-location)
alt | uint32_t | 18 | 4 | GPS altitude, in meters*10
horiz1 | uint16_t[12] | 22 | 24 | Horizontal probe 1 electric field- raw adc value, 1 per 5 seconds
horiz2 | uint16_t[12] | 46 | 24 | Horizontal probe 2 electric field- raw adc value, 1 per 5 seconds
horizD | uint16_t[12] | 70 | 24 | Horizontal delta electric field- raw adc value, 1 per 5 seconds
vert1 | uint16_t[12] | 94 | 24 | Vertical probe 1 electric field- raw adc value
vert2 | uint16_t[12] | 118 | 24 | Vertical probe 2 electric field- raw adc value
vertD | uint16_t[12] | 142 | 24 | Vertical delta electric field- raw adc value
compassX | uint16_t[12] | 166 | 24 | Magnetic field x component- raw compass value, 1 per 5 seconds
compassY | uint16_t[12] | 190 | 24 | Magnetic field y component- raw compass value, 1 per 5 seconds
compassZ | uint16_t[12] | 214 | 24 | Magnetic field y component- raw compass value, 1 per 5 seconds
cVert1 | uint16_t[15] | 238 | 30 | Vertical probe 1 conductivity data- raw adc value, see [note](#conductivity)
cVert2 | uint16_t[15] | 268 | 30 | Vertical probe 2 conductivity data- raw adc value, see [note](#conductivity)
ballast | uint8_t | 298 | 1 | Ballast status flags- see [table below](#ballast-status)
cutdown | uint8_t | 299 | 1 | Cutdown status flags- see [table below](#cutdown-status)
Ctime   | uint32_t | 300 | 4 | GPS time when last conductivity measurement was taken
GPSSats | uint8_t | 304 | 1 | Number of satellites GPS is connected to ~(0-12)
RBSig   | uint8_t | 305 | 1 | Signal strength "bars" on RockBLOCK (0-5)
Commands | uint8_t | 306 | 1 | Number of commands sent to the RockBLOCK from the ground station
AltTemp | uint32_t | 307 | 4 | Temperature read by altimeter, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
AltPress | uint32_t | 311 | 4 | Pressure read by altimeter, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Vbat+ | uint16_t | 315 | 2 | Positive battery voltage, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Vbat- | uint16_t | 317 | 2 | Negative battery voltage, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
3V6batV | uint16_t | 319 | 2 | 3.6V battery voltage, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
7V_I | uint16_t | 321 | 2 | Current drawn on +-7V rail, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
3.3V_I | uint16_t | 323 | 2 | Current drawn on 3.3V rail, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tbat | uint16_t | 325 | 2 | Temperature of batteries, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tcomp | uint16_t | 327 | 2 | Temperature of computing board, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tmag | uint16_t | 329 | 2 | Temperature read by magnetometer, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tadc1 | uint16_t | 331 | 2 | Temperature read by ADC1, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tadc2 | uint16_t | 333 | 2 | Temperature read by ADC2, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Text | uint16_t | 335 | 2 | Temperature outside of the payload, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Trock | uint16_t | 337 | 2 | Temperature of the RockBLOCK, [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)

# GPS location:
Latitude and longitude are encoded with a sign bit.

Bit 31 is set if the coordinate is negative, and bits 0:30 store the magnitude of the coordinate.

Convert the magnitude to decimal- the resulting value is the coordinate in dddmm.mmmm

`0x02D378F0 -> +0x02D378F0 -> + 47413488 -> + 47°41.3488'`

`0x8746F188 -> -0x0746F188 -> -122089864 -> -122° 8.9864'`

# Conductivity:
Conductivity data is is collected over a 15-second interval at a rate of 10 points per second.

Each packet contains 1.5 seconds of data, the data is interleaved between packets so that the curve of data can be seen if a packet is dropped. The time that a specific value was taken at 
t = (((index * 10) + (sequence % 10)) * 0.1s ) + 15s

# Yikes bits:
name     | position | mask | description
---------|----------|------|-------------
reset    |0         |0x01  | True on the first packet after a PIC reset
looprate |1         |0x02  | True if the main loop takes more than 100ms to complete
gpstick  |2         |0x04  | True if GPS pulse-per-second input early/late/missing
rberror  |3         |0x08  | True if RockBlock returns ERROR
rbtime   |4         |0x10  | True if RockBlock soft or firm timeout
gpslock  |5         |0x20  | True if GPS failed to lock within current packet
condpol  |6         |0x40  | Indicates polarity of conductivity probes, 0: Upper probe charged, 1: Lower probe charged

# Ballast Status:
name     | value (HEX)  | value (DEC)  | description
---------|--------------|--------------|------------
Idle     |0x00          | 0            | Not currently active 
Success  |0x01          | 1            | Completed successfully
Address Fail |0x02      | 2            | Failed to address
Arm Fail |0x03          | 3            | Failed to arm 
Fire Fail|0x04          | 4            | Failed to fire
Acknowledge |0xAC       | 172          | Acknowledging a request to drop ballast

# Cutdown Status:
name     | value (HEX)   | value (DEC)  | description
---------|---------------|--------------|------------
Idle     |0x00           | 0            | Not currently active 
Success  |0x01           | 1            | Completed successfully
In Progress |0x02        | 2            | Waiting for response from XBee
PIC16 Fail |0x03         | 3            | PIC16 failed to respond when cutdown was requested 
Timeout  |0x04           | 4            | No response received from XBee after 125 seconds
Cutdown Fail |0x05       | 5            | Message received from XBee was not correct
Acknowledge |0xAC        | 172          | Acknowledging a request to initiate cutdown


By default, packet values are 0xDEAD, these values are to be ignored.