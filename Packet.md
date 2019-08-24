# **Endianness: Little**

# **Packet version:⑥**
name | type | start | size | read time | description
-----|------|-------|------|-----------|------------
version | uint8_t | 0 | 1 | N/A | PayloadID/Protocol version. Most significant 4 bits hold the Payload ID. Least significant 4 bits hold the packet version (6).
yikes | uint8_t | 1 | 1 | N/A | Error code bits- see [table below](#yikes-bits)
seq | uint16_t | 2 | 2 | N/A | Sequence ID- 0 on boot, increments each packet
time | uint32_t | 4 | 4 | 35.5s | GPS time, Unix epoch time (seconds since 01/01/1970, 00:00:00UTC)
lat | int32_t | 8 | 4 | 35.5s | GPS latitude, see [note](#gps-location)
lon | int32_t | 12 | 4 | 35.5s | GPS longitude, see [note](#gps-location)
alt | uint32_t | 16 | 4 | 35.5s | GPS altitude, in meters*10
horiz1 | int16_t[12] | 20 | 24 | (i*5 + 0.1)s | Horizontal probe 1 electric field- raw adc value, 1 per 5 seconds
horiz2 | int16_t[12] | 44 | 24 | (i*5 + 0.1)s | Horizontal probe 2 electric field- raw adc value, 1 per 5 seconds
horizD | int16_t[12] | 68 | 24 | (i*5 + 0.2)s | Horizontal delta electric field- raw adc value, 1 per 5 seconds
vert1 | int16_t[12] | 92 | 24 | (i*5 + 0.3)s | Vertical probe 1 electric field- raw adc value
vert2 | int16_t[12] | 116 | 24 | (i*5 + 0.3)s | Vertical probe 2 electric field- raw adc value
vertD | int16_t[12] | 140 | 24 | (i*5 + 0.4)s | Vertical delta electric field- raw adc value
compassX | int16_t[12] | 164 | 24 | (i*5 + 0.1)s | Magnetic field x component- raw compass value, 1 per 5 seconds
compassY | int16_t[12] | 188 | 24 | (i*5 + 0.1)s | Magnetic field y component- raw compass value, 1 per 5 seconds
compassZ | int16_t[12] | 212 | 24 | (i*5 + 0.1)s | Magnetic field y component- raw compass value, 1 per 5 seconds
cVert1 | int16_t[15] | 236 | 30 | (i + 15 + (seq%10)*0.1)s | Vertical probe 1 conductivity data- raw adc value, see [note](#conductivity)
cVert2 | int16_t[15] | 266 | 30 | (i + 15 + (seq%10)*0.1)s | Vertical probe 2 conductivity data- raw adc value, see [note](#conductivity)
ballast | uint8_t | 296 | 1 | N/A | Ballast status flags- see [table below](#ballast-status)
cutdown | uint8_t | 297 | 1 | N/A | Cutdown status flags- see [table below](#cutdown-status)
Ctime   | uint32_t | 298 | 4 | 35.5s | GPS time when last conductivity measurement was taken
GPSSats | uint8_t | 302 | 1 | 35.5s | Number of satellites GPS is connected to ~(0-12)
RBSig   | uint8_t | 303 | 1 | 45s | Signal strength "bars" on RockBLOCK (0-5)
Commands | uint8_t | 304 | 1 | N/A | Number of commands sent to the RockBLOCK from the ground station
AltTemp | uint32_t | 305 | 4 | 35.6s | Temperature read by altimeter, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
AltPress | uint32_t | 309 | 4 | 35.8s | Pressure read by altimeter, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Vbat+ | uint16_t | 313 | 2 | 35.6s | Positive battery voltage, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Vbat- | uint16_t | 315 | 2 | 35.7s | Negative battery voltage, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
3V6batV | uint16_t | 317 | 2 | 35.8s | 3.6V battery voltage, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
7V_I | uint16_t | 319 | 2 | 36s | Current drawn on +-7V rail, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
3.3V_I | uint16_t | 321 | 2 | 36s | Current drawn on 3.3V rail, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tbat | uint16_t | 323 | 2 | 36.1 | Temperature of batteries, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tcomp | uint16_t | 325 | 2 | 36.1 | Temperature of computing board, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tmag | int16_t | 327 | 2 | 36.3 | Temperature read by magnetometer, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tadc1 | int16_t | 329 | 2 | 36.4 | Temperature read by ADC1, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Tadc2 | int16_t | 331 | 2 | 36.3 | Temperature read by ADC2, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Text | uint16_t | 333 | 2 | 36.2 | Temperature outside of the payload, see [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
Trock | uint16_t | 335 | 2 | 36.2 | Temperature of the RockBLOCK, [Supervision Decoding](https://github.com/keleuk/GlobalCircuit/wiki/Supervision-Value-Decoding)
RBIMEI | uint16_t | 337 | 2 | N/A | Last 4 digits of RockBLOCK IMEI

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