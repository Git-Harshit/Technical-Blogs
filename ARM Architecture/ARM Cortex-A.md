# ARM Cortex-A

* Generic Interrupt Controller (GIC) for Interrupt Handling.
* Memory Management Unit (MMU) to manage memory access.

## Exception Levels

Exception Levels control the privilege of access by Software.

Following are the four exception levels for Software:

- EL0 (User Mode): Unprivileged. Applications running here Have restricted access to Web and memory relying on the us for system resources
- EL1 (Kernel Mode): Privileged. privileged this is their standard operating systems like the Limits Kernel Android or Windows run it handles memory management unit and device drivers
- EL2 (Hypervisor Mode): Virtualization. Manages multiple guest operating systems running in EL1. It handles stage-2 address translation and isolates different OS instances.
- EL3 (Monitor Mode): Highest Privilege. Handles the transition between the secure and non-secure worlds (TrustZone). It runs initial boot code and low-level platform firmware (like ARM Trusted Firmware).