# Problem
* ADC inputs are clamped between GND and VCC
* We need to be able to sample negative voltages
# Ideas
Differential mode sampling, ADC-=ProbeGND=GND+1.024, ADC+=Probe
* Less complexity in probes
* High input impedance
* More complexity in ADC
* Multiple GNDs

Differential mode sampling, ADC-=ProbeGND=GND, ADC+=Probe+1.024
* Single GND
* High input impedance
* Less complexity in ADC
* More complexity in probes
* Half ADC range wasted

Single-ended sampling, ADC-=ProbeGND=GND, ADC+=Probe+1.024
* Full use of ADC range
* Single GND
* Less complexity in ADC
* More complexity in probes
* Low input impedance
