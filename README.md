# -2-linux
# Выполнение ДЗ 2:
## работа с mdadm
### Задание
• Добавить в виртуальную машину несколько дисков
• Собрать RAID-0/1/5/10 на выбор
• Сломать и починить RAID
• Создать GPT таблицу, пять разделов и смонтировать их в системе.
Собрать RAID-0/1/5/10 — на выбор:
Определим какого уровня RAID будем собирать. Для этого посмотрим, какие блочные устройства у нас есть и исходя из их количества, размера и поставленной задачи, определимся.

Сделаем это  несколькими способами:

● fdisk -l
● lsblk
● lshw

root@ubuntu:~# fdisk -l
Disk /dev/loop0: 1.66 GiB, 1777532928 bytes, 3471744 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop1: 523.25 MiB, 548667392 bytes, 1071616 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop2: 925.91 MiB, 970883072 bytes, 1896256 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop3: 4 KiB, 4096 bytes, 8 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop4: 73.91 MiB, 77504512 bytes, 151376 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop5: 245.13 MiB, 257036288 bytes, 502024 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop6: 11.13 MiB, 11673600 bytes, 22800 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop7: 516.01 MiB, 541073408 bytes, 1056784 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/sda: 64 GiB, 68719476736 bytes, 134217728 sectors
Disk model: QEMU HARDDISK   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop8: 91.69 MiB, 96141312 bytes, 187776 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop9: 10.83 MiB, 11354112 bytes, 22176 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop11: 576 KiB, 589824 bytes, 1152 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop10: 49.29 MiB, 51687424 bytes, 100952 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop12: 209.98 MiB, 220176384 bytes, 430032 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop13: 112.56 MiB, 118026240 bytes, 230520 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
root@ubuntu:~# lsblk
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0    7:0    0   1.7G  1 loop /rofs
loop1    7:1    0 523.3M  1 loop 
loop2    7:2    0 925.9M  1 loop 
loop3    7:3    0     4K  1 loop /snap/bare/5
loop4    7:4    0  73.9M  1 loop /snap/core22/2045
loop5    7:5    0 245.1M  1 loop /snap/firefox/6565
loop6    7:6    0  11.1M  1 loop /snap/firmware-updater/167
loop7    7:7    0   516M  1 loop /snap/gnome-42-2204/202
loop8    7:8    0  91.7M  1 loop /snap/gtk-common-themes/1535
loop9    7:9    0  10.8M  1 loop /snap/snap-store/1270
loop10   7:10   0  49.3M  1 loop /snap/snapd/24792
loop11   7:11   0   576K  1 loop /snap/snapd-desktop-integration/315
loop12   7:12   0   210M  1 loop /snap/thunderbird/769
loop13   7:13   0 112.6M  1 loop /snap/ubuntu-desktop-bootstrap/413
sda      8:0    0    64G  0 disk 
sr0     11:0    1   5.9G  0 rom  /cdrom
root@ubuntu:~# lshw
ubuntu                      
    description: Computer
    product: Standard PC (Q35 + ICH9, 2009)
    vendor: QEMU
    version: pc-q35-10.0
    width: 64 bits
    capabilities: smbios-2.8 dmi-2.8 smp vsyscall32
    configuration: boot=normal uuid=fe7da219-66ea-4a0e-b8f4-f92be4c6a498
  *-core
       description: Motherboard
       physical id: 0
     *-cpu
          description: CPU
          product: Intel Core Processor (Skylake)
          vendor: Intel Corp.
          physical id: 400
          bus info: cpu@0
          version: 6.94.3
          slot: CPU 0
          size: 2GHz
          capacity: 2GHz
          width: 64 bits
          capabilities: fpu fpu_exception wp de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx rdtscp x86-64 constant_tsc rep_good nopl xtopology cpuid pni pclmulqdq ssse3 fma cx16 sse4_1 sse4_2 x2apic movbe popcnt aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch pti fsgsbase bmi1 avx2 smep bmi2 erms rdseed adx smap xsaveopt xgetbv1 arat
          configuration: cores=8 enabledcores=8 microcode=1 threads=16
     *-memory
          description: System Memory
          physical id: 1000
          size: 4GiB
          capabilities: ecc
          configuration: errordetection=multi-bit-ecc
        *-bank
             description: DIMM RAM
             vendor: QEMU
             physical id: 0
             slot: DIMM 0
             size: 4GiB
     *-firmware
          description: BIOS
          vendor: EFI Development Kit II / OVMF
          physical id: 0
          version: 0.0.0
          date: 02/06/2015
          size: 96KiB
          capabilities: uefi virtualmachine
     *-pci
          description: Host bridge
          product: 82G33/G31/P35/P31 Express DRAM Controller
          vendor: Intel Corporation
          physical id: 100
          bus info: pci@0000:00:00.0
          version: 00
          width: 32 bits
          clock: 33MHz
        *-network
             description: Ethernet interface
             product: 82540EM Gigabit Ethernet Controller
             vendor: Intel Corporation
             physical id: 1
             bus info: pci@0000:00:01.0
             logical name: enp0s1
             version: 03
             serial: 96:57:05:3b:17:f9
             size: 1Gbit/s
             capacity: 1Gbit/s
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master rom ethernet physical tp 10bt 10bt-fd 100bt 100bt-fd 1000bt-fd autonegotiation
             configuration: autonegotiation=on broadcast=yes driver=e1000 driverversion=6.14.0-27-generic duplex=full ip=192.168.64.3 latency=0 link=yes multicast=yes port=twisted pair speed=1Gbit/s
             resources: irq:21 memory:c0040000-c005ffff ioport:6080(size=64) memory:80000000-8003ffff
        *-display
             description: Display controller
             product: Virtio 1.0 GPU
             vendor: Red Hat, Inc.
             physical id: 2
             bus info: pci@0000:00:02.0
             logical name: /dev/fb0
             version: 01
             width: 64 bits
             clock: 33MHz
             capabilities: msix bus_master cap_list fb
             configuration: depth=32 driver=virtio-pci latency=0 mode=1280x800 resolution=1280,800 visual=truecolor xres=1280 yres=800
             resources: iomemory:80-7f irq:22 memory:c0069000-c0069fff memory:800000000-800003fff
           *-virtio0 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@0
                configuration: driver=virtio_gpu
        *-multimedia
             description: Audio device
             product: 82801FB/FBM/FR/FW/FRW (ICH6 Family) High Definition Audio Controller
             vendor: Intel Corporation
             physical id: 3
             bus info: pci@0000:00:03.0
             logical name: card0
             logical name: /dev/snd/controlC0
             logical name: /dev/snd/hwC0D0
             logical name: /dev/snd/pcmC0D0c
             logical name: /dev/snd/pcmC0D0p
             version: 01
             width: 32 bits
             clock: 33MHz
             capabilities: msi bus_master cap_list
             configuration: driver=snd_hda_intel latency=0
             resources: irq:50 memory:c0060000-c0063fff
        *-usb:0
             description: USB controller
             product: uPD720200 USB 3.0 Host Controller
             vendor: NEC Corporation
             physical id: 4
             bus info: pci@0000:00:04.0
             version: 03
             width: 64 bits
             clock: 33MHz
             capabilities: msix pciexpress msi xhci bus_master cap_list
             configuration: driver=xhci_hcd latency=0
             resources: iomemory:80-7f irq:20 memory:800010000-800013fff
           *-usbhost:0
                product: xHCI Host Controller
                vendor: Linux 6.14.0-27-generic xhci-hcd
                physical id: 0
                bus info: usb@5
                logical name: usb5
                version: 6.14
                capabilities: usb-2.00
                configuration: driver=hub slots=4 speed=480Mbit/s
           *-usbhost:1
                product: xHCI Host Controller
                vendor: Linux 6.14.0-27-generic xhci-hcd
                physical id: 1
                bus info: usb@6
                logical name: usb6
                version: 6.14
                capabilities: usb-3.00
                configuration: driver=hub slots=4 speed=5000Mbit/s
        *-communication
             description: Communication controller
             product: Virtio console
             vendor: Red Hat, Inc.
             physical id: 5
             bus info: pci@0000:00:05.0
             version: 00
             width: 64 bits
             clock: 33MHz
             capabilities: msix bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: iomemory:80-7f irq:21 ioport:6040(size=64) memory:c0068000-c0068fff memory:800004000-800007fff
           *-virtio1 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@1
                configuration: driver=virtio_console
        *-generic:0
             description: Unclassified device
             product: Virtio filesystem
             vendor: Red Hat, Inc.
             physical id: 6
             bus info: pci@0000:00:06.0
             version: 00
             width: 64 bits
             clock: 33MHz
             capabilities: msix bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: iomemory:80-7f irq:22 ioport:6160(size=32) memory:c0067000-c0067fff memory:800008000-80000bfff
           *-virtio2 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@2
                configuration: driver=9pnet_virtio
        *-generic:1
             description: Unclassified device
             product: Virtio RNG
             vendor: Red Hat, Inc.
             physical id: 7
             bus info: pci@0000:00:07.0
             version: 00
             width: 64 bits
             clock: 33MHz
             capabilities: msix bus_master cap_list
             configuration: driver=virtio-pci latency=0
             resources: iomemory:80-7f irq:23 ioport:6140(size=32) memory:c0066000-c0066fff memory:80000c000-80000ffff
           *-virtio3 UNCLAIMED
                description: Virtual I/O device
                physical id: 0
                bus info: virtio@3
                configuration: driver=virtio_rng
        *-usb:1
             description: USB controller
             product: 82801I (ICH9 Family) USB UHCI Controller #1
             vendor: Intel Corporation
             physical id: 1d
             bus info: pci@0000:00:1d.0
             version: 03
             width: 32 bits
             clock: 33MHz
             capabilities: uhci bus_master
             configuration: driver=uhci_hcd latency=0
             resources: irq:16 ioport:6120(size=32)
           *-usbhost
                product: UHCI Host Controller
                vendor: Linux 6.14.0-27-generic uhci_hcd
                physical id: 1
                bus info: usb@1
                logical name: usb1
                version: 6.14
                capabilities: usb-1.10
                configuration: driver=hub slots=2 speed=12Mbit/s
        *-usb:2
             description: USB controller
             product: 82801I (ICH9 Family) USB UHCI Controller #2
             vendor: Intel Corporation
             physical id: 1d.1
             bus info: pci@0000:00:1d.1
             version: 03
             width: 32 bits
             clock: 33MHz
             capabilities: uhci bus_master
             configuration: driver=uhci_hcd latency=0
             resources: irq:17 ioport:6100(size=32)
           *-usbhost
                product: UHCI Host Controller
                vendor: Linux 6.14.0-27-generic uhci_hcd
                physical id: 1
                bus info: usb@3
                logical name: usb3
                version: 6.14
                capabilities: usb-1.10
                configuration: driver=hub slots=2 speed=12Mbit/s
        *-usb:3
             description: USB controller
             product: 82801I (ICH9 Family) USB UHCI Controller #3
             vendor: Intel Corporation
             physical id: 1d.2
             bus info: pci@0000:00:1d.2
             version: 03
             width: 32 bits
             clock: 33MHz
             capabilities: uhci bus_master
             configuration: driver=uhci_hcd latency=0
             resources: irq:18 ioport:60e0(size=32)
           *-usbhost
                product: UHCI Host Controller
                vendor: Linux 6.14.0-27-generic uhci_hcd
                physical id: 1
                bus info: usb@4
                logical name: usb4
                version: 6.14
                capabilities: usb-1.10
                configuration: driver=hub slots=2 speed=12Mbit/s
        *-usb:4
             description: USB controller
             product: 82801I (ICH9 Family) USB2 EHCI Controller #1
             vendor: Intel Corporation
             physical id: 1d.7
             bus info: pci@0000:00:1d.7
             version: 03
             width: 32 bits
             clock: 33MHz
             capabilities: ehci bus_master
             configuration: driver=ehci-pci latency=0
             resources: irq:19 memory:c0065000-c0065fff
           *-usbhost
                product: EHCI Host Controller
                vendor: Linux 6.14.0-27-generic ehci_hcd
                physical id: 1
                bus info: usb@2
                logical name: usb2
                version: 6.14
                capabilities: usb-2.00
                configuration: driver=hub slots=6 speed=480Mbit/s
              *-usb:0
                   description: Human interface device
                   product: QEMU QEMU USB Tablet
                   vendor: QEMU
                   physical id: 1
                   bus info: usb@2:1
                   logical name: input1
                   logical name: /dev/input/event1
                   logical name: /dev/input/mouse0
                   version: 0.00
                   serial: 28754-0000:00:1d.7-1
                   capabilities: usb-2.00 usb
                   configuration: driver=usbhid maxpower=100mA speed=480Mbit/s
              *-usb:1
                   description: Mouse
                   product: QEMU QEMU USB Mouse
                   vendor: QEMU
                   physical id: 2
                   bus info: usb@2:2
                   logical name: input2
                   logical name: /dev/input/event2
                   logical name: /dev/input/mouse1
                   version: 0.00
                   serial: 89126-0000:00:1d.7-2
                   capabilities: usb-2.00 usb
                   configuration: driver=usbhid maxpower=100mA speed=480Mbit/s
              *-usb:2
                   description: Keyboard
                   product: QEMU QEMU USB Keyboard
                   vendor: QEMU
                   physical id: 3
                   bus info: usb@2:3
                   logical name: input3
                   logical name: /dev/input/event3
                   logical name: input3::capslock
                   logical name: input3::compose
                   logical name: input3::kana
                   logical name: input3::numlock
                   logical name: input3::scrolllock
                   version: 0.00
                   serial: 68284-0000:00:1d.7-3
                   capabilities: usb-2.00 usb
                   configuration: driver=usbhid maxpower=100mA speed=480Mbit/s
        *-isa
             description: ISA bridge
             product: 82801IB (ICH9) LPC Interface Controller
             vendor: Intel Corporation
             physical id: 1f
             bus info: pci@0000:00:1f.0
             version: 02
             width: 32 bits
             clock: 33MHz
             capabilities: isa bus_master
             configuration: driver=lpc_ich latency=0
             resources: irq:0
           *-pnp00:00
                product: PnP device PNP0b00
                physical id: 0
                capabilities: pnp
                configuration: driver=rtc_cmos
           *-pnp00:01
                product: PnP device PNP0c01
                physical id: 1
                capabilities: pnp
                configuration: driver=system
        *-sata
             description: SATA controller
             product: 82801IR/IO/IH (ICH9R/DO/DH) 6 port SATA Controller [AHCI mode]
             vendor: Intel Corporation
             physical id: 1f.2
             bus info: pci@0000:00:1f.2
             logical name: scsi0
             logical name: scsi1
             version: 02
             width: 32 bits
             clock: 33MHz
             capabilities: sata msi ahci_1.0 bus_master cap_list emulated
             configuration: driver=ahci latency=0
             resources: irq:46 ioport:60c0(size=32) memory:c0064000-c0064fff
           *-cdrom
                description: DVD reader
                product: QEMU DVD-ROM
                vendor: QEMU
                physical id: 0
                bus info: scsi@0:0.0.0
                logical name: /dev/cdrom
                logical name: /dev/sr0
                logical name: /cdrom
                version: 2.5+
                capabilities: removable audio dvd
                configuration: ansiversion=5 mount.fstype=iso9660 mount.options=ro,noatime,nojoliet,check=s,map=n,blocksize=2048,iocharset=utf8 state=mounted status=ready
              *-medium
                   physical id: 0
                   logical name: /dev/cdrom
                   logical name: /cdrom
                   capabilities: gpt-1.00 partitioned partitioned:gpt
                   configuration: guid=b5416491-a6d3-42b2-a3f6-260427bcf601 mount.fstype=iso9660 mount.options=ro,noatime,nojoliet,check=s,map=n,blocksize=2048,iocharset=utf8 state=mounted
                 *-volume:0 UNCLAIMED
                      description: data partition
                      vendor: Windows
                      physical id: 1
                      serial: b5416491-a6d3-42b2-a3f7-260427bcf601
                      capacity: 6046MiB
                      capabilities: precious readonly
                      configuration: name=ISO9660
                 *-volume:1 UNCLAIMED
                      description: Windows FAT volume
                      vendor: mkfs.fat
                      physical id: 2
                      version: FAT12
                      serial: 73b7-988d
                      size: 15EiB
                      capabilities: boot fat initialized
                      configuration: FATs=2 filesystem=fat label=ESP name=Appended2
                 *-volume:2 UNCLAIMED
                      description: data partition
                      vendor: Windows
                      physical id: 3
                      serial: b5416491-a6d3-42b2-a3f5-260427bcf601
                      capacity: 299KiB
                      capabilities: precious readonly
                      configuration: name=Gap1
           *-disk
                description: ATA Disk
                product: QEMU HARDDISK
                physical id: 1
                bus info: scsi@1:0.0.0
                logical name: /dev/sda
                version: 2.5+
                serial: QM00003
                size: 64GiB (68GB)
                configuration: ansiversion=5 logicalsectorsize=512 sectorsize=512
        *-serial
             description: SMBus
             product: 82801I (ICH9 Family) SMBus Controller
             vendor: Intel Corporation
             physical id: 1f.3
             bus info: pci@0000:00:1f.3
             version: 02
             width: 32 bits
             clock: 33MHz
             capabilities: bus_master
             configuration: driver=i801_smbus latency=0
             resources: irq:16 ioport:6000(size=64)
  *-input:0
       product: Power Button
       physical id: 1
       logical name: input0
       logical name: /dev/input/event0
       capabilities: platform
  *-input:1
       product: spice vdagent tablet
       physical id: 2
       logical name: input5
       logical name: /dev/input/event4
       logical name: /dev/input/js0
       logical name: /dev/input/mouse2
       
root@ubuntu:~# sudo lshw -short | grep disk
/0/100/1f.2/0      /dev/cdrom  disk           QEMU DVD-ROM
/0/100/1f.2/0/0    /dev/cdrom  disk           
/0/100/1f.2/1      /dev/sda    disk           68GB QEMU HARDDISK
root@ubuntu:~# sudo fdisk -l
Disk /dev/loop0: 1.66 GiB, 1777532928 bytes, 3471744 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop1: 523.25 MiB, 548667392 bytes, 1071616 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop2: 925.91 MiB, 970883072 bytes, 1896256 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop3: 4 KiB, 4096 bytes, 8 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop4: 73.91 MiB, 77504512 bytes, 151376 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop5: 245.13 MiB, 257036288 bytes, 502024 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop6: 11.13 MiB, 11673600 bytes, 22800 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop7: 516.01 MiB, 541073408 bytes, 1056784 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/sda: 64 GiB, 68719476736 bytes, 134217728 sectors
Disk model: QEMU HARDDISK   
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop8: 91.69 MiB, 96141312 bytes, 187776 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop9: 10.83 MiB, 11354112 bytes, 22176 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop11: 576 KiB, 589824 bytes, 1152 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop10: 49.29 MiB, 51687424 bytes, 100952 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop12: 209.98 MiB, 220176384 bytes, 430032 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop13: 112.56 MiB, 118026240 bytes, 230520 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

Занулим на всякий случай суперблоки:
root@ubuntu:~# mdadm --zero-superblock --force /dev/sd{b,c,d,e,f}
mdadm: Couldn't open /dev/sdb for write - not zeroing
mdadm: Couldn't open /dev/sdc for write - not zeroing
mdadm: Couldn't open /dev/sdd for write - not zeroing
mdadm: Couldn't open /dev/sde for write - not zeroing
mdadm: Couldn't open /dev/sdf for write - not zeroing
можно создавать рейд следующей командой:
root@ubuntu:~# mdadm --create --verbose /dev/md0 -l 6 -n 5 /dev/sd{b,c,d,e,f}
mdadm: layout defaults to left-symmetric
mdadm: cannot open /dev/sdb: No such file or directory

Проверим, что RAID собрался нормально:

root@ubuntu:~# cat /proc/mdstat
Personalities : [linear] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10] 
unused devices: <none>

Далее Сломать и починить RAID
Сделать это можно, например, искусственно “зафейлив” одно из блочных устройств командной:

[root@mdadm ~]$ mdadm /dev/md0 --fail /dev/sde
mdadm: set /dev/sde faulty in /dev/md0
Посмотрим, как это отразилось на RAID:

root@ubuntu:~# cat /proc/mdstat
Personalities : [linear] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10] 
unused devices: <none>
root@ubuntu:~# mdadm -D /dev/md0
/dev/md0:
mdadm: cannot open /dev/md0: No such file or directory
-bash: /dev/md0:: No such file or directory
root@ubuntu:~# mdadm -D /dev/md0
mdadm: cannot open /dev/md0: No such file or directory
root@ubuntu:~# mdadm /dev/md0 --fail /dev/sde
mdadm: error opening /dev/md0: No such file or directory
root@ubuntu:~# cat /proc/mdstat
Personalities : [linear] [raid0] [raid1] [raid6] [raid5] [raid4] [raid10] 
unused devices: <none>


Удалим “сломанный” диск из массива:
mdadm /dev/md0 --remove /dev/sde
root@ubuntu:~# mdadm /dev/md0 --remove /dev/sde
mdadm: error opening /dev/md0: No such file or directory
oot@ubuntu:~# for i in $(seq 1 5); do sudo mkfs.ext4 /dev/md0p$i; done
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p1 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p2 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p3 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p4 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p5 does not exist and no size was specified.
root@ubuntu:~# mkdir -p /raid/part{1,2,3,4,5}
root@ubuntu:~# for i in $(seq 1 5); do mount /dev/md0p$i /raid/part$i
> done
mount: /raid/part1: special device /dev/md0p1 does not exist.
       dmesg(1) may have more information after failed mount system call.
mount: /raid/part2: special device /dev/md0p2 does not exist.
       dmesg(1) may have more information after failed mount system call.
mount: /raid/part3: special device /dev/md0p3 does not exist.
       dmesg(1) may have more information after failed mount system call.
mount: /raid/part4: special device /dev/md0p4 does not exist.
       dmesg(1) may have more information after failed mount system call.
mount: /raid/part5: special device /dev/md0p5 does not exist.
       dmesg(1) may have more information after failed mount system call.
root@ubuntu:~# mkdir -p /raid/part{1,2,3,4,5}
>Представим, что мы вставили новый диск в сервер и теперь нам нужно добавить его в RAID. Делается это так:

[root@mdadm ~]$ mdadm /dev/md0 --add /dev/sde
mdadm: added /dev/sde

Диск должен пройти стадию rebuilding. Например, если это был RAID-1 (зеркало), то данные должны скопироваться на новый диск.

Процесс rebuild-а можно увидеть в выводе следующих команд:

[root@mdadm ~]$ cat /proc/mdstat
Personalities : [raid6] [raid5] [raid4]
md0 : active raid6 sde[5] sdf[4] sdd[2] sdc[1] sdb[0]
761856 blocks super 1.2 level 6, 512k chunk, algorithm 2 [5/4] [UUU_U]
[========>............] recovery = 44.6% (113664/253952) finish=0.0min
speed=113664K/sec

[root@mdadm ~]$ mdadm -D /dev/md0
Number Major Minor RaidDevice State
0 8 16 0 active sync /dev/sdb
1 8 32 1 active sync /dev/sdc
2 8 48 2 active sync /dev/sdd
5 8 64 3 spare rebuilding /dev/sde

Создать GPT таблицу, пять разделов и смонтировать их в системе
root@ubuntu:~# parted -s /dev/md0 mklabel gpt
Error: Could not stat device /dev/md0 - No such file or directory.
root@ubuntu:~# for i in $(seq 1 5); do sudo mkfs.ext4 /dev/md0p$i; done
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p1 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p2 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p3 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p4 does not exist and no size was specified.
mke2fs 1.47.0 (5-Feb-2023)
The file /dev/md0p5 does not exist and no size was specified.
root@ubuntu:~# mkdir -p /raid/part{1,2,3,4,5}
><img width="754" height="698" alt="image" src="https://github.com/user-attachments/assets/03f85a25-4ab5-4f28-b3b2-dd29e13b076e" />


