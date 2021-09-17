
#### References:
- [PIC24FV16KM204 Datasheet see Sections 9.0 & 11.0](https://github.com/alex-aleyan/DM240013/blob/main/docs/PIC24FV16KM204-Family-Data-Sheet-DS30003030C.pdf)
- Diagram:

    <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/oscillator/clock_diagram.PNG" width="600">

    - **CLKDIV[10-8]** reg or CLKDIV.RCDIV[2-0] bitfield controls postscaler for the **8 MHz** or **500 KHz oscillator**.
    - **Clock Control Logic**: OSCCON[10-8] reg or OSCON.NOSC0[2:0] bitfield controls the **source oscillator (XT, HS, EC, FRCPLL, XTPLL, HSPLL, ECPLL, FRCPLL, FRCDIV, LPRC, SOSC)**.
    - **CLKDIV[14-12]** reg or CLKDIV.DOZE bitfield controls the **CPU/CLKO** postscaler.
    - **REFOCON[15:8]** reg or REFOCON.RODIV[3:0] bitfield controls the **REFO** postscaler
- Register Map:

    <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/oscillator/FSRs.PNG" width="1000">

### Project:
- [Source Code](https://github.com/alex-aleyan/DM240013/tree/main/proj/ex00_oscillators/hello_world.X)



