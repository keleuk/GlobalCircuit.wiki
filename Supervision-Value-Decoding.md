This page contains the calculations to use on the raw supervision values in each packet.

### Altimeter Temperature
Temperature recorded by the altimeter module inside of the payload. (unsigned 32 bits)

Value/100 = °K

### Altimeter Pressure
Pressure recorded by the altimeter module inside of the payload. (unsigned 32 bits)

ValueH/100 = mBars

### Vbat+
Positive battery voltage. (unsigned 16 bits)

Value * 3.3 / 1023 * 3.004 = V

### Vbat-
Negative battery voltage. (unsigned 16 bits)

Value * 3.3 / 1023 * -3.25 = V

### 3V6batV
3.6V battery voltage. (unsigned 16 bits)

Value * 3.3 / 1023 * 5/3 = V

### 7V_I
Current drawn on +-7V rail. (unsigned 16 bits)

Value * 3.3 / 1023 * 51 = mA

### 3.3V_I
Current drawn on 3.3V rail. (unsigned 16 bits)

Value * 3.3 / 1023 * 500 = mA

### Tbat
Temperature of the batteries. (unsigned 16 bits)

Value * 3.3 / 1023 * 111 = °K

### Tcomp
Temperature of the computing board. (unsigned 16 bits)

Value * 3.3 / 1023 * 111 = °K

### Tmag
Temperature recorded by the magnetometer. (signed 16 bits)

Value + ~10 = °C

### Tadc1
Temperature read by ADC1. (signed 16 bits)

Value * 0.03125 = °C

### Tadc2
Temperature read by ADC2 (signed 16 bits)

Value * 0.03125 = °C

### Trock
Temperature of the RockBLOCK (unsigned 16 bits)

((Value * 3.3 / 1023) - 2.7) * 100 = °C

### Text
Temperature external to the payload. (unsigned 16 bits, ID=0)

((Value * 3.3 / 1023) - 2.7) * 100 = °C
