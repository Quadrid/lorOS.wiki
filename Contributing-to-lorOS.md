Hello! If you'd like to contribute to lorOS, you will find some useful information here.

The Installation process works as follows:
1) The System Locale gets written to the vda file.
2) All partitions get extended to eliminate unwanted free space (diskpart1.script). If this script succeeds, there are too many partitions, so we'll only continue if it "fails"
3) The C:\ Drive gets shrunk (diskpart2.script)
4) A QEMU virtual machine gets started, which has access to the host drive (/dev/sda in the vm). It also has access to the locale through /dev/vda, the hostname through /dev/vdb, the packages to install after the base system through /dev/vdc, the services to enable through /dev/vdd and a part of the install script through /dev/vde. First, /root/install.sh gets executed, which can be modified at archiso/airootfs/root/install.sh in the repo. After modifying it, the iso has to be rebuilt. After install.sh has finished installing the base system using vda-vdd, it executes /dev/vde. This way, the iso doesn't have to be rebuilt that often. The vda-vde files are in the root of the repo.
5) grubx64.efi gets backed up and another grub gets installed to it's original location through Windows. This tells the UEFI about the new bootloader. The backup then gets restored.

After a reboot, the new system continues by linking the Windows user accounts and the installation is finished.