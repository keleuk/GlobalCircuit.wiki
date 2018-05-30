# Problem
* ADC inputs are clamped between GND and VCC
* We need to be able to sample negative voltages
* Maximum ADC range: ±1.024v

# Questions
* Is ±2.048 range worth the complexity of level-shifting?
* Tradeoff: multiple grounds vs level-shifting in probes
* ^If level-shifting, can we lower the input impedance to double the precision?

# Ideas

Range can be doubled
* ADC VCC can be increased to 5v
* Offsets would be increased to 2.048
* Range would be increased to ±2.048
* Level-shifting needed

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
