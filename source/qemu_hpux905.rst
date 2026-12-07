=====================
HP-UX 9.05 on QEMU
=====================

HP-UX 9.05 (1994) installs from the original CDs and runs the HP VUE desktop
on QEMU's emulated HP 9000/715 workstation (``-M 715``). This page walks
through a graphical install, from an empty disk to the VUE login.

.. important::

   - You need QEMU 11.2 or newer. Older versions cannot install HP-UX 9.05.

.. image:: media/hpux905-qemu-18-vue-login.png


What you need
=============

Download the Install and Core CDs from the Internet Archive item
`hp-ux-9.05-s700-May1994 <https://archive.org/details/hp-ux-9.05-s700-May1994>`__.
The two Support CDs in the same item are not needed.

.. list-table::
   :header-rows: 1

   * - CD
     - File
     - Size (bytes)
   * - Install
     - `HP-UX 9.05 S700 Install Disc B2826-13668.iso
       <https://archive.org/download/hp-ux-9.05-s700-May1994/HP-UX%209.05%20S700%20Install%20Disc%20B2826-13668.iso>`__
     - 13205504
   * - Core
     - `HP-UX 9.05 S700 Core B2826-13669.iso
       <https://archive.org/download/hp-ux-9.05-s700-May1994/HP-UX%209.05%20S700%20Core%20B2826-13669.iso>`__
     - 233717760

Checksums::

    MD5     b74452c5d20018e0c67487c7076d391b  HP-UX 9.05 S700 Install Disc B2826-13668.iso
    MD5     71e7c5451708683c02e6f0a07c47ea9c  HP-UX 9.05 S700 Core B2826-13669.iso
    SHA256  01a09fafb534fa24b4d8cad6fed99272081ac7db8c6faa44d81d3e97de7557ff  HP-UX 9.05 S700 Install Disc B2826-13668.iso
    SHA256  99ae32f4305255050fa1c2223f534e4838d8473276cdcb2470b6bc675611af60  HP-UX 9.05 S700 Core B2826-13669.iso

Rename the files to the short names used below, and create the hard disk.
HP-UX 9 lays out its boot area correctly only on disk models listed in
``/etc/disktab``, so the image is exactly the size of a 2 GB Seagate
ST12400N, and QEMU presents it as that model::

    mv "HP-UX 9.05 S700 Install Disc B2826-13668.iso" install.iso
    mv "HP-UX 9.05 S700 Core B2826-13669.iso" core.iso
    qemu-img create -f qcow2 hpux905.qcow2 2147678720


Install
=======

Start QEMU with the Install CD::

    qemu-system-hppa -M 715 -m 128 \
      -drive file=install.iso,if=scsi,index=2,media=cdrom,format=raw \
      -drive file=hpux905.qcow2,if=none,id=hd6,format=qcow2,cache=writethrough \
      -device scsi-hd,drive=hd6,bus=scsi.0,scsi-id=6,vendor=SEAGATE,product=ST12400N \
      -boot d -nic user -icount shift=4 -monitor stdio

``cache=writethrough`` is needed because HP-UX 9 never flushes the disk's
cache. ``-icount shift=4`` is needed because the VUE X server's timing
calibration fails without it. To use a VNC viewer instead of the QEMU window,
add ``-vnc :0`` and connect to port 5900.

The installer runs in the QEMU window and uses the keyboard only. Click the
window first so that it receives your keys. The terminal where you started
QEMU shows the ``(qemu)`` prompt of the QEMU monitor, which you need to change
CDs.
Click a screenshot to enlarge it.

.. list-table::
   :header-rows: 1
   :widths: 30 34 36

   * - Screen
     - Answer
     -
   * - EISA configuration note, then the welcome screen
     - Return, Return
     -
   * - Root disk ``SEAGATE ST12400N``
     - Return
     - .. image:: media/hpux905-qemu-02-root-disk.png
          :width: 240
   * - Long file names
     - ``y``, Return
     -
   * - Swap space
     - Ctrl-X keeps the proposed size
     - .. image:: media/hpux905-qemu-04-swap.png
          :width: 240
   * - Erase the disk and copy the base system
     - ``y``, Return
     -
   * - Keyboard language, after a reboot from the hard disk about a minute
       later
     - Return for ``PS2_DIN_US_English``, or Space until your layout is shown
     -
   * - Insert the Core CD
     - Go to the terminal where you started QEMU. Because of
       ``-monitor stdio`` it shows the QEMU monitor's ``(qemu)`` prompt.
       Press Return there if the prompt is not visible. Type
       ``change scsi0-cd2 core.iso raw`` and press Return. QEMU prints
       nothing when the change works. Then click the QEMU window and press
       Return there.
     - .. image:: media/hpux905-qemu-07-insert-core.png
          :width: 240
   * - Main menu
     - Return on ``Select All Filesets on the Source Media``
     - .. image:: media/hpux905-qemu-08-main-menu.png
          :width: 240
   * - Next menu
     - Return on ``Start Loading Now``
     -
   * - Confirm loading
     - ``y``, without Return
     -
   * - Loading
     - Wait. The installer loads 165 filesets, builds a kernel and reboots.
       This takes about six minutes on a fast PC, although its own estimate
       is several hours.
     - .. image:: media/hpux905-qemu-11-loading.png
          :width: 240

After the reboot, HP-UX asks for the basic system settings. Each answer ends
with Return. The host name and time zone are examples.

.. list-table::
   :header-rows: 1
   :widths: 30 34 36

   * - Question
     - Answer
     -
   * - Network
     - ``n``. You can set it up later (see `Networking`_).
     -
   * - Continue
     - ``y``
     -
   * - Host name, up to 8 characters
     - ``hp715``, then ``y`` to confirm
     -
   * - Location and time zone
     - ``1`` (North America or Hawaii), ``3`` (Eastern Standard/Daylight),
       ``y``
     - .. image:: media/hpux905-qemu-14-timezone.png
          :width: 240
   * - Clock, still in April 1994
     - ``y`` to keep it. The installer accepts only the years 1970 to 1999,
       so you set the real date after the first login.
     - .. image:: media/hpux905-qemu-15-clock.png
          :width: 240
   * - Root password
     - ``n`` for none, or ``y`` to set one
     -

The system then boots to a text ``Console Login:`` prompt.


Set the date and start VUE
==========================

Log in as ``root``. Without a root password there is no password prompt. To
``Is your console one of the following: a 2392A, 2393A, 2397A or 700/92?``,
answer ``y``.

HP-UX ignores a hardware clock that is more than a year ahead of the file
system's last write. After the install that write is in 1994, so HP-UX never
takes the time from QEMU, and SAM fails with ``unable to execute
/usr/sam/bin/kcbe``. Set the current UTC time once as ``date -u MMDDhhmmYY``,
here 6 December 2026, 22:41. Then change the default run level from 2, which
has only the text console, to 4, which starts VUE, and reboot::

    date -u 1206224126
    sed 's/init:2:/init:4:/' /etc/inittab > /tmp/it
    cp /tmp/it /etc/inittab
    cd /
    /etc/shutdown -r -y 0

.. image:: media/hpux905-qemu-17-date-inittab.png

From now on HP-UX takes the time from QEMU at every boot.


Run HP-UX
=========

Boot the installed system from the hard disk, with an empty CD drive::

    qemu-system-hppa -M 715 -m 128 \
      -drive if=scsi,index=2,media=cdrom \
      -drive file=hpux905.qcow2,if=none,id=hd6,format=qcow2,cache=writethrough \
      -device scsi-hd,drive=hd6,bus=scsi.0,scsi-id=6,vendor=SEAGATE,product=ST12400N \
      -boot c -nic user -icount shift=4 -monitor stdio

The VUE login appears in under a minute. If the screen is black, the screen
saver has blanked it. Move the mouse to wake it. Log in as ``root``, leaving
the password empty if you set none. The terminal icon in the lower row of the
front panel opens a terminal, and ``sam`` starts SAM, the system
administration tool.

.. image:: media/hpux905-qemu-19-sam.png

To shut down, run ``shutdown -h 0`` as root and quit QEMU once it says
``Halted``, or type ``system_powerdown`` in the QEMU monitor.

There is no sound, and the guest clock runs fast while the system is idle.


Networking
==========

The guest is on QEMU's user-mode network, but HP-UX was installed standalone,
so its network card has no address. Bring it up as root after each boot::

    ifconfig lan0 10.0.2.15 netmask 255.255.255.0 up
    route add default 10.0.2.2 1

The guest can then reach the host as 10.0.2.2 and the internet through it
(``ping``, ``ftp``, ``telnet``). For name lookups, put ``nameserver
10.0.2.3`` in ``/etc/resolv.conf``. Connections from the host into the guest
are not set up.
