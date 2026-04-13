# Epsilon

Epsilon is the operating system of NumWorks calculators.

By "operating system" we mean the calculator's firmware, not an OS in the sense of Windows or Linux. It is an embedded program based on an ARM Cortex-M7 architecture.

Epsilon is a semi-closed system: part of its code is accessible, notably the userland ([available here](https://github.com/numworks/epsilon)), but the kernel and the bootloader remain closed (the latter being locked).

This was not always the case. Before version 16 of Epsilon, all the code was truly open source. However, following issues related to exam mode certification, NumWorks decided to close part of the code.

Epsilon is not the only system available for NumWorks calculators. There are other alternatives, such as [Omega](https://getomega.dev/) or [Upsilon](https://getupsilon.web.app/) (forks of the project). However, if your calculator has an Epsilon version greater than or equal to 16 (which is the case for all N0115 and N0120 models), then the bootloader is locked, and it is not possible to install any system other than the official Epsilon version.