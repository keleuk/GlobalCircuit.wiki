TL;DR Version:  
•Only the exact setup listed below is currently guaranteed to work given that it's the only setup we've tested  

•Install on Windows 10  

•MPLAB X IDE:  
••Version: "MPLAB IDE X v2.00"  
••Download Page URL: http://www.microchip.com/development-tools/pic-and-dspic-downloads-archive  
••Direct Download URL: http://ww1.microchip.com/downloads/en/DeviceDoc/MPLABX-v2.00-windows-installer.zip  
•••Make sure to accept all driver installations  
•••Make sure to install the xc32 compiler (follow steps below)  

•MPLAB Compiler:  
••Version: "MPLAB® XC32/32++ Compiler v2.05"  
••Download Page URL: http://www.microchip.com/mplab/compilers  
••Direct Download URL: http://www.microchip.com/mplabxc32windows  
•••Make sure to add xc32 to PATH  

•For creating MPLAB project  
••Family: 32-bit MCU's (PIC32)  
••Device: PIC32MX360F512L  
••"Select Tool": ICD3  
••"Select Compiler": XC32  

•Programming Digilent "Universal Development Board" Board (WITHOUT EXTERNAL POWER SOURCE):  
••Change "Project Properties -> ICD3 -> Power -> Power target from ICD 3" to be checked  
••Change "Project Properties -> ICD3 -> Power -> Voltage Level" to "3.25"  

•Programming CEREBOT 32MX4 Board:  
••Change (in project) "Device" to be "PIC32MX460F512L"  
••Plug in USB cable to board  
••Change (in project) "Hardware Tool" to be the newly populated option under "SKDE PIC32" beginning with "S/N"  
