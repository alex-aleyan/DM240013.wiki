### Timer1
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
- Page 11 from 3[9704a.pdf](https://github.com/alex-aleyan/DM240013/blob/main/docs/datasheets/39704a.pdf)
    ```c++
    /* The following code example will enable Timer1 interrupts, load the Timer1
    Period register and start Timer1 using an asynchronous external clock and
    a 1:8 prescaler setting.
    When a Timer1 period match interrupt occurs, the interrupt service
    routine must clear the Timer1 interrupt status flag in software.
    */
    T1CON = 0x00; //Stops the Timer1 and reset control reg.
    TMR1 = 0x00; //Clear contents of the timer register
    PR1 = 0x8CFF; //Load the Period register with the value 0x8CFF
    IPC0bits.T1IP = 0x01; //Setup Timer1 interrupt for desired priority level
    // (this example assigns level 1 priority)
    IFS0bits.T1IF = 0; //Clear the Timer1 interrupt status flag
    IEC0bits.T1IE = 1; //Enable Timer1 interrupts
    T1CON = 0x8012; //Start Timer1 with prescaler settings at 1:8 and
    //clock source set to the external clock in the
    //asynchronous mode
    /* Example code for Timer1 ISR*/
    void __attribute__((__interrupt__, __shadow__)) _T1Interrupt(void)
    {
    /* Interrupt Service Routine code goes here */
    IFS0bits.T1IF = 0; //Reset Timer1 interrupt flag and Return from ISR
    }
    ```