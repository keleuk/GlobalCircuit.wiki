# **Endianness: Little**

# **Packet version:⑤**
name | type | start | size | description
-----|------|-------|------|---------------
version | uint8_t | 0 | 1 | Protocol version- Increments with each change to packet structure
yikes | uint8_t | 1 | 1 | Error code bits- see [table below](#yikes-bits)
seq | uint16_t | 2 | 2 | Sequence ID- 0 on boot, increments each packet
time | uint32_t | 4 | 4 | GPS time, see [note](#gps-time)
lat | uint32_t | 8 | 4 | GPS latitude, see [note](#gps-location)
lon | uint32_t | 12 | 4 | GPS longitude, see [note](#gps-location)
alt | uint32_t | 16 | 4 | GPS altitude, in meters*10
horiz1 | uint16_t[12] | 20 | 24 | Horizontal probe 1 electric field- raw adc value, 1 per 5 seconds
horiz2 | uint16_t[12] | 44 | 24 | Horizontal probe 2 electric field- raw adc value, 1 per 5 seconds
horizD | uint16_t[12] | 68 | 24 | Horizontal delta electric field- raw adc value, 1 per 5 seconds
vert1 | uint16_t[12] | 92 | 24 | Vertical probe 1 electric field- raw adc value
vert2 | uint16_t[12] | 116 | 24 | Vertical probe 2 electric field- raw adc value
vertD | uint16_t[12] | 140 | 24 | Vertical delta electric field- raw adc value
compassX | uint16_t[12] | 164 | 24 | Magnetic field x component- raw compass value, 1 per 5 seconds
compassY | uint16_t[12] | 188 | 24 | Magnetic field y component- raw compass value, 1 per 5 seconds
compassZ | uint16_t[12] | 212 | 24 | Magnetic field y component- raw compass value, 1 per 5 seconds
cVert1 | uint16_t[15] | 236 | 30 | Vertical probe 1 conductivity data- raw adc value, see [note](#conductivity)
cVert2 | uint16_t[15] | 266 | 30 | Vertical probe 2 conductivity data- raw adc value, see [note](#conductivity)
sup | sup_t | 296 | 4 | Supervision Field- see [table below](#sup-field)
ballast | uint8_t | 300 | 1 | Ballast status flags- see [table below](#ballast-status)
cutdown | uint8_t | 301 | 1 | Cutdown status flags- see [table below](#cutdown-status)
Ctime   | uint32_t | 302 | 4 | GPS time when last conductivity measurement was taken

# GPS time:
To decode GPS time, convert to decimal- the resulting value is the time in hhmmss

`0x00034A01 -> 215553 -> 21:55:53 UTC`

# GPS location:
Latitude and longitude are encoded with a sign bit.

Bit 31 is set if the coordinate is negative, and bits 0:30 store the magnitude of the coordinate.

Convert the magnitude to decimal- the resulting value is the coordinate in dddmm.mmmm

`0x02D378F0 -> +0x02D378F0 -> + 47413488 -> + 47°41.3488'`

`0x8746F188 -> -0x0746F188 -> -122089864 -> -122° 8.9864'`

# Conductivity:
Conductivity data is is collected over a 15-second interval at a rate of 10 points per second.

Each packet contains 1.5 seconds of data, the data is interweaved between packets so that the curve of data can be seen if a packet is dropped. The time that a specific value was taken at 
t = ((index * 10) + (sequence % 10)) * 100ms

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

# Sup field:
<table>
<tr><th></th><th colspan=4>Byte offset</th></tr>
<tr><th>Packet ID (mod 10)</th><th>3</th><th>2</th><th>1</th><th>0</th></tr>
<tr><td>0</td><td colspan=4>Temperature</td></tr>
<tr><td>1</td><td colspan=4>Pressure</td></tr>
<tr><td>2</td><td colspan=2>V2</td><td colspan=2>V1</td></tr>
<tr><td>3</td><td colspan=2>I1</td><td colspan=2>V3</td></tr>
<tr><td>4</td><td colspan=2>I3</td><td colspan=2>I2</td></tr>
<tr><td>5</td><td colspan=2>T2</td><td colspan=2>T1</td></tr> 
<tr><td>6</td><td colspan=2>Tmag</td><td colspan=2>T3</td></tr>
<tr><td>7</td><td colspan=2>Tadc2</td><td colspan=2>Tadc1</td></tr>
<tr><td>8</td><td colspan=2>TRB</td><td colspan=2>Text</td></tr>

</table>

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

# Conductivity example:
~~~
   -01:00:	Flight begin
    00:00:	Send packet id=0 (first packet)
    ...
    09:00:	Conductivity begin
    09:15:	Conductivity end
    10:00:	Transmit conductivity 09:00.0-09:01.5
    11:00:	Transmit conductivity 09:01.5-09:03.0
    ...
    19:00:	Transmit conductivity 09:13.5-09:15.0
    19:00:	Conductivity begin
    19:15:	Conductivity end
    20:00:	Transmit conductivity 19:00.0-19:01.5
    21:00:	Transmit conductivity 19:01.5-19:03.0
~~~


By default, packet values are 0xDEAD, these values are to be ignored.