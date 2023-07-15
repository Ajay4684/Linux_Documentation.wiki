3. What is kdump?

Kernel Dump is a program used to capture the system dump in the event of kernel crashes, kdump reserves a small portion of memory for the second kernel called crash kernel. This crash kernel is used to capture the system dump whenever the system crashes, these system dumps can be used to analyze issue and fix it.

[Kdump]is a way to acquire a crashed Linux kernel dump, but finding documents that explain its usage and internals can be challenging. In this article, I'll examine the basics of kdump usage and look at the internals of kdump/kexec kernel implementation.

[Kexec] is a Linux kernel-to-kernel boot loader that helps to boot the second kernel from the context of first kernel. Kexec shuts down the first kernel, bypasses the BIOS or firmware stage, and jumps to second kernel. Thus, reboots become faster in absence of the BIOS stage.

https://www.ibm.com/docs/en/linux-on-systems?topic=kdump-how-works

https://www.linuxtechi.com/how-to-enable-kdump-on-rhel-7-and-centos-7/

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/kernel_administration_guide/kernel_crash_dump_guide

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/kernel_administration_guide/kernel_crash_dump_guide#tabl-supported-kdump-filtering-levels