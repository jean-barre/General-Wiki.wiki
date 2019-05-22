**The following information were gathered while I tried to turn my mid 2019
Apple MacBook into a Debian machine.**

**EFI** is a type of firmware, meaning that it's software built into the
computer to handle low-level tasks.
Most importantly, the firmware controls the computer's boot process, which in
turn means that EFI-based computers boot differently than do BIOS-based
computers.  

This type of firmware have a **Fast Boot option**.  
Once this option enabled, the grub menu shows up before any USB device can be
red. Thus it is why USB live media cannot be booted in this mode.  
A good workaround is to use **rEFInd**.

**Clonezilla** is a good/small OS for cloning/restoring a disk, using either
partitions directly or using images.
