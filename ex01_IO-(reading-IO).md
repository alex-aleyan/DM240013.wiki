### References:
- [PIC24FV16KM204 Datasheet see Sections 9.0 & 11.0](https://github.com/alex-aleyan/DM240013/blob/main/docs/PIC24FV16KM204-Family-Data-Sheet-DS30003030C.pdf)
### Overview:
- Diagram:

    <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/io_ports/port_structure.PNG" width="800">

    - **TRIS** - Data Direction register.
        - Determines whether the pin is an input (1) or an output (0). 
        - inputs after a Reset.  
    - **ANS** - Analog Select register:
        - Used in conjunction with the **TRIS** register - controls the operation of the **A/D** (Analog/Digital) port pins. 
        - The port pins that are desired as **analog inputs** must have their corresponding **TRIS** bit set (1; input).
    - **LAT** 
        - Reads from the Data **Latch** register (**LATx**), read the **latch**. 
        - Writes to the **latch**, write the **latch**.
    - **PORT**
        - Reads from the **port** (**PORTx**), read the **port** pins;
        - Writes to the **port** pins, write the **latch**.
    - **ODCx** - Open-Drain Control register (associated with each port):
        - Setting any of the bits configures the corresponding pin to act as an open-drain output (1).
- Register Map ([see page 55](https://github.com/alex-aleyan/DM240013/blob/main/docs/PIC24FV16KM204-Family-Data-Sheet-DS30003030C.pdf)):

    <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/io_ports/port_reg_map.PNG" width="1000">
    <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/io_ports/port_reg_map_ans.PNG" width="1000">
### Project:
- [Source Code](https://github.com/alex-aleyan/DM240013/tree/main/proj/ex01_digital_io/ex01_digital_io.X)



