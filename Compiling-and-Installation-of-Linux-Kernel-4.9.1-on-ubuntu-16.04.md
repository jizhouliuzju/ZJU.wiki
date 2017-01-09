**# 1:Compiling the Linux kernel 4.9.1 as the following steps:**

(1)Downloading the kernel source code on https://www.kernel.org/

(2)tar xvf linux-4.9.1.tar.xz

(3)cd linux-4.9.1

(4)make menuconfig. configuring the necessary features of the kernel.

(5)make -j 10. For improving the compiling progress,you can distributed the compiling task to several process. 
During the progress of compiling ,There may be some errors due to the loss of lib or tools.You can install them accordingly.

(6)sudo make modules_install

(7)sudo make install. correcting the warnings 

(8)reboot


**# 2:warnings during the installation of the new kernel **

 (1)W: plymouth: The plugin label.so is missing, the selected theme might not work as expected
     solution:

        sudo apt-get install plymouth 

（2）mdadm: /etc/mdadm/mdadm.conf defines no arrays
    solution:
        step 1 : /usr/share/mdadm/mkconf > /etc/mdadm/mdadm.conf

        step 2 : update-initramfs -u

        step 3 : reboot