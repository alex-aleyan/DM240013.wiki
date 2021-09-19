### References:
- [PIC24FV16KM204-Family-Data-Sheet](https://github.com/alex-aleyan/DM240013/blob/main/docs/PIC24FV16KM204-Family-Data-Sheet-DS30003030C.pdf)
- [MCCP/SCCP (Multi/Single Campture/Compare/PWM/Timer)](https://github.com/alex-aleyan/DM240013/blob/main/docs/datasheets/30003035b.pdf)
### Overview:
- **Single output modules (SCCPs)** provide only **1 PWM output**. 
- **Multiple output modules (MCCPs)** can provide up to **6 PWM outputs** and an extended range of power control features, depending on the pin count of the particular device.
- The module can operate in one of three major modes:
    - General Purpose Timer.
    - Input Capture.
    - Output Compare/PWM.
- **SCCP & MCCP modules** can be operated only in one of the three major modes at any time; the module must be reconfigured for the new mode.
- **All three modes** share a **time base generator** and a **common timer register** pair (**CCPxTMRH/CCPxTMRHL**);

- **SFR**s:

  <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/mccp/mccp_sfr.PNG" width="1000">
