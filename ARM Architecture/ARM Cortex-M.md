# Cortex-M Microcontrollers

* 16 generic-purpose CPU registers.
* Nested Vector Interrupt Controller (NVIC) for Interrupt-Handling.
* Optionally, includes Memory Protection Unit (MPU).

## Execution Modes

- Thread (user) Mode
    - Used to execute normal application code.
    - Entered after reset.
    - Executes tasks, main functions, and RTOS threads.
    - Can operate in privileged or unprivileged state.
    - Can use either Main Stack Pointer (MSP) or Process Stack Pointer (PSP).
    - Controls privilege and stack selection
- Handler Mode
    - Used to execute exception handlers.
    - Entered automatically when an exception occurs.
    - Always privileged.
    - Always uses the Main Stack Pointer (MSP).
    - Exits when the exception handler completes, typically through exception return.
    - Cannot change mode/stack selection

- Important registers
    - CONTROL register
        - Bit 0 (nPRIV): Privilege level in Thread Mode.
        - Bit 1 (SPSEL): Selects MSP or PSP in Thread Mode.
    - MSP: Main Stack Pointer.
    - PSP: Process Stack Pointer.
    - IPSR: Identifies the currently executing exception.
    - xPSR: Contains processor status information, including exception number.

## References

https://support.arm.com/documentation/107706/0100/Introduction-to-the-Armv8-M-exception-Model