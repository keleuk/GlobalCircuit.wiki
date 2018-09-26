name | type | start | size | description
-----|------|-------|------|---------------
version | uint8_t | 0 | 1 | Protocol version- Increments with each change to packet structure
yikes | uint8_t | 1 | 1 | Error code bits- see [table below](#yikes-bits)
seq | uint16_t | 2 | 2 | Sequence ID- 0 on boot, increments each packet
time | uint32_t | 4 | 4 | TODO
lat | uint32_t | 8 | 4 | TODO
lon | uint32_t | 12 | 4 | TODO
alt | uint32_t | 16 | 4 | TODO
horiz1 | uint16_t[12] | 20 | 24 | Horizontal probe 1 electric field- raw adc value, 1 per 5 seconds
horiz2 | uint16_t[12] | 44 | 24 | Horizontal probe 2 electric field- raw adc value, 1 per 5 seconds
horizD | uint16_t[12] | 68 | 24 | Horizontal delta electric field- raw adc value, 1 per 5 seconds
vert1 | uint16_t | 92 | 2 | Vertical probe 1 electric field- raw adc value
vert2 | uint16_t | 94 | 2 | Vertical probe 2 electric field- raw adc value
vertD | uint16_t | 96 | 2 | Vertical delta electric field- raw adc value
compassX | uint16_t[12] | 98 | 24 | Magnetic field x component- raw compass value, 1 per 5 seconds
compassY | uint16_t[12] | 122 | 24 | Magnetic field y component- raw compass value, 1 per 5 seconds
cVert1 | uint16_t[15] | 146 | 30 | Vertical probe 1 conductivity data- raw adc value, see [note](conductivity)
cVert1 | uint16_t[15] | 176 | 30 | Vertical probe 2 conductivity data- raw adc value, see [note](conductivity)
sup | sup_t | 206 | 4 | TODO

# Conductivity:
Conductivity data is is collected over a 15-second interval at a rate of 10 points per second.

Each packet contains 1.5 seconds of data, with the first data point having been taken at t=1.5*(seq%10)

# Yikes bits:
name     | position | mask | description
---------|----------|------|-------------
reset    |0         |0x01  | True on the first packet after a PIC reset
looprate |1         |0x02  | True if the main loop takes more than 100ms to complete
gpstick  |2         |0x04  | True if GPS pulse-per-second input early/late/missing
rberror  |3         |0x08  | True if RockBlock returns ERROR
rbtime   |4         |0x10  | True if RockBlock soft or firm timeout