# ARM Cortex-R

* Tightly Coupled Memory (TCM) - On-chip memory connected directly to the core for predictable, single-cycle access.
* Includes Memory Protection Unit (MPU)
* Only Cortex-R52 includes a MMU support for running Linux.
* Features a real-time interrupt controller.

## Execution Modes

The ARM Cortex-R processors (such as Cortex-R4, R5, R7 and R52) use a mode-based execution model. It supports 7 processor modes:
- User (USR) - Normal application execution. It is 
- Fast Interrupt Request (FIQ) - Handles high-priority fast interrupts
- Interrupt Request (IRQ) - Handles normal interrupts
- Supervisor (SVC) - OS operations and system calls
- Abort (ABT) - Handles memory access faults
- Undefined (UND) - Handles undefined instructions
- System (SYS) - Privileged OS execution

CPSR register indicates the mode of operation:

| Mode | CPSR[4:0] |
|------|-----------|
| User | 10000 |
| FIQ | 10001 |
| IRQ | 10010 |
| SVC | 10011 |
| Abort | 10111 |
| Undefined | 11011 |
| System | 11111 |