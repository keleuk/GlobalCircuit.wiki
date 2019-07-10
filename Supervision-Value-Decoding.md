This page contains the calculations to use on the raw supervision values in each packet. Each packet contains 32 bits of supervision data, this will either contain one 32 bit value, or two 16 bit values. The values that are sent are dependent on the packet sequence % 10.

32 bit values are displayed as two separate 16 bit values in the ground station. ID corresponds to the significance of that value:

ID=1 -> most significant 16 bits.

ID=0 -> least significant 16 bits.

# Sequence 0 
### Altimeter Temperature
Temperature recorded by the altimeter module inside of the payload. (unsigned 32 bits)

ValueH -> ID=1

ValueL -> ID=0

(ValueH*65536 + ValueL)/100 = °K

# Sequence 1 
### Altimeter Pressure
Pressure recorded by the altimeter module inside of the payload. (unsigned 32 bits)

ValueH -> ID=1

ValueL -> ID=0

(ValueH*65536 + ValueL)/100 = mBars

# Sequence 2
### Vbat-
Negative battery voltage. (unsigned 16 bits, ID=1)

Value * 3.3 / 1023 * -3.25 = V
### Vbat+
Positive battery voltage. (unsigned 16 bits, ID=0)

Value * 3.3 / 1023 * 3.004 = V

# Sequence 3
### I1
Current drawn on +-7V/+-5V rail. (unsigned 16 bits, ID=1)

Value * 3.3 / 1023 * 51 = mA

### V3.6
3.6V battery voltage. (unsigned 16 bits, ID=0)

Value * 3.3 / 1023 * 5/3 = V

# Sequence 4
### I3
UNCONNECTED (unsigned 16 bits, ID=1)

### I2
Current drawn on 3.3V rail. (unsigned 16 bits, ID=0)

Value * 3.3 / 1023 * 500 = mA

# Sequence 5
### T2
Internal payload temperature on the circuit. (unsigned 16 bits, ID=1)

Value * 3.3 / 1023 * 111 = °K

### T1
Internal payload temperature on batteries. (unsigned 16 bits, ID=0)

Value * 3.3 / 1023 * 111 = °K

# Sequence 6
### Tmag
Temperature recorded by the magnetometer inside of the payload. (signed 16 bits, ID=1)

Value + ~10 = °C

### T3
UNCONNECTED (unsigned 16 bits, ID=0)

# Sequence 7
### Tadc2
UNCONNECTED (unsigned 16 bits, ID=1)

### Tadc1
UNCONNECTED (unsigned 16 bits, ID=0)

# Sequence 8
### TRockBlock
UNCONNECTED (unsigned 16 bits, ID=1)

### Texternal
Temperature external to the payload. (unsigned 16 bits, ID=0)

((Value * 3.3 / 1023) - 2.2) * 100 = °C