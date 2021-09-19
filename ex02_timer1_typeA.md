### References:
- [Timer Datasheet](https://github.com/alex-aleyan/DM240013/blob/main/docs/datasheets/39704a.pdf)
### Overview:

  <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/timer1/timer1_diag_00.PNG" width="800">

  <img src="https://github.com/alex-aleyan/DM240013/blob/main/docs/wiki/timer1/sfr_00.PNG" width="1000">

- Timer1 is free-running, interval timer/counter. 
- Timer1 can operate in three modes:
    - 16-Bit Timer.
    - 16-Bit Synchronous Counter (external clock source for the timer **IS** synchronized with the system clock).
    - 16-Bit Asynchronous Counter (external clock source for the timer **IS NOT** synchronized with the system clock).
- Timer1 supports these features:
    -  Timer Gate Operation (timer counts up as long as HIGH signal is present on a pin)
    -  Selectable Prescaler Settings.
    -  Timer Operation During CPU Idle and Sleep modes.
    - Interrupt on 16-Bit Period Register Match or Falling Edge of External Gate Signal.
- Registers of interest:
    - **T1CON** - Timer Configuration.
    - **PR1** - Timer Period.
    - **TMR1** - Current Timer Value.
    - **IEC0** - Interrupt Enable (1 bit).
    - **IPC0** - Interrupt Priority (3 bits).
    - **IFS0** - Interrupt Flag (1 bit).
- FIXME (rewrite based on main.c) To configure Timer1 for operation:
    1. Select the timer prescaler ratio using the **T1CONbits.TCKPS[1:0]** bits.
    1. Set the Clock and Gating modes using the **T1CONbits.TCS** and **T1CONbits.TGATE** bits.
    1. Set or clear the **T1CONbits.TSYNC** bit to configure synchronous or asynchronous operation.
    1. Load the timer period value into the **PR1** register.
    1. Set the **T1CONbits.TON** bit (= 1).
    1. If interrupts are required: 
        1. Clear the Timer1 Interrupt Enable bit, **IEC0bits.T1IE**.
        1. Clear the interrupt flag, **IFS0bits.T1IF** 
        1. Set the interrupt priority, **IPC0bits.T1IP[2:0]**.
        1. Set the Timer1 Interrupt Enable bit, **IEC0bits.T1IE**.
- FIXME (rewrite based on main.c) Page 11 from 3[9704a.pdf](https://github.com/alex-aleyan/DM240013/blob/main/docs/datasheets/39704a.pdf)
    ```c++
    
    /* The following code example will enable Timer1 interrupts, load the Timer1
    Period register and start Timer1.
    When a Timer1 period match interrupt occurs, the interrupt service
    routine must clear the Timer1 interrupt status flag in software.
    */
    T1CON = 0x00; //Stops the Timer1 and reset control reg.
    TMR1 = 0x00; //Clear contents of the timer register
    PR1 = 0xFFFF; //Load the Period register with the value 0xFFFF
    IPC0bits.T1IP = 0x01; //Setup Timer1 interrupt for desired priority level
    
    // (This example assigns level 1 priority)
    IFS0bits.T1IF = 0; //Clear the Timer1 interrupt status flag
    IEC0bits.T1IE = 1; //Enable Timer1 interrupts
    T1CONbits.TON = 1; //Start Timer1 with prescaler settings at 1:1 and
    //clock source set to the internal instruction cycle
    
    /* Example code for Timer1 ISR*/
    void __attribute__((__interrupt__, __shadow__)) _T1Interrupt(void)
    {
        /* Interrupt Service Routine code goes here */
        IFS0bits.T1IF = 0; //Reset Timer1 interrupt flag and Return from ISR
    }
    ```
### Project:
- [Source Code](https://github.com/alex-aleyan/DM240013/tree/main/proj/ex02_timer1/ex02_timer1.X)
