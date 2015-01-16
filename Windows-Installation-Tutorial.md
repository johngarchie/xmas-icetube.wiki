[quote]My advice would be to read the instruction to flash the firmware by Jarchie after testing the UsbtinyISP.  --PhilD13[/quote]

Sage advice.  Taking things one step at a time is definitely a good idea.
Okay...  the first step is to download and install all the necessary tools.

If you don't already have a good text editor, you'll need one  for editing the various plain-text files.  I recommend [url=http://notepad-plus-plus.org/]Notepad++[/url] for newbies.  It's free, intuitive, and fairly powerful.

Since Windows does not come with a standard set of Unix/Linux tools, you'll need to install those as well.  I recommend [url=http://www.cygwin.com/]Cygwin[/url].  When the installer prompts you with a list of packages to install, change the Perl group from "Default" to "Install."  Why?  Both Adafruit's firmware and xmas-icetube use Perl scripts during compilation, and other alternative firmwares probably do the same.

The last set of tools you'll need to install is the GNU GCC AVR software development tools; I recommend [url=http://sourceforge.net/projects/winavr/files/WinAVR/]WinAVR[/url].


Okay... so you've got all the tools installed.  Time to examine the xmas-icetube package.

Download xmas-icetube from [url=https://github.com/johngarchie/xmas-icetube/]GitHub[/url] using the "Download ZIP" link, and extract the files to a suitable location.  I usually use [b]C:\Users\jarchie\Documents\[/b], and will use that directory here.  Examine the list of files now in [b]C:\Users\jarchie\Documents\xmas-icetube-master\[/b].

[b]EDIT:[/b]  The firmware files have been moved into a firmware subdirectory, so the firmware files would now be in [b]C:\Users\jarchie\Documents\xmas-icetube-master\firmware\[/b].

The first file you should notice is the plain-text [b]README[/b] which contains installation instructions and other important information.  The [b]CREDITS[/b], [b]LICENSE[/b], and [b]MENUS[/b] files are all plain-text documentation files.

The source code files end in [b].c[/b] and [b].h[/b].  Open the main file, [b]icetube.c[/b], in Notepad++.  At the top of [b]icetube.c[/b], you'll see comment lines starting with "//" which provide human readable descriptions of each [b].c[/b] file.  But the compiler needs a more precise description of each [b].c[/b] file, and that is what the [b].h[/b] files do.  The contents of the [b].c[/b] and [b].h[/b] files will be mostly unintelligible unless/until you've learned C.  That's completely okay.

The last important file is the [b]Makefile[/b].  The [b]Makefile[/b] automates the compilation process so you can compile the code with one simple command.  Open the Makefile and look through it.  Human readable comments start with "#"--not with "//" like in the [b].c[/b] and [b].h[/b] files.  The first part of the [b]Makefile[/b] contains a lot of variable definitions.  The second part of the file contains rules for how the computer should compile the firmware.  The contents of the [b]Makefile[/b] will be mostly unintelligible unless/until you've learned Makefile syntax.  That's completely okay.

The remaining [b].gitignore[/b] file is not used when compiling or installing the firmware.  It is only used when modifying the firmware and committing those changes to a git repository.


Okay...  so you know what comes in the xmas-icetube package.  Time to modify the configuration to suit your needs.

Open the [b]README[/b] and view the installation section.  The first step is to edit the [b]Makefile[/b] and [b]config.h[/b] as necessary, so open these in files in Notepad++.

In the [b]Makefile[/b], look for where the AVRISP and AVRDUDEOPT variables are defined.  Recall that everything after a "#" on each line is a comment.  These variables happen to be already set appropriately for programming with the USBtinyISP, so you actually don't need to change the Makefile at all.

Read the [b]config.h[/b] file.  It's mostly composed of human readable comments describing the different options.  Recall that anything after "//" on each line is a comment.  You may enable or disable different features by commenting and uncommenting the macro definitions.  Because you need GPS support, you will need to uncomment the GPS_TIMEKEEPING macro by changing the line that reads
[code]
// #define GPS_TIMEKEEPING
[/code]to
[code]
#define GPS_TIMEKEEPING
[/code]The GPS_TIMEKEEPING macro is now defined, thereby enabling support for the Ultimate GPS Module.


Okay...  with that one line change, you are now ready to compile, which is done from a command line shell.

Open the Cygwin Terminal to start BASH (the [u]B[/u]ourne-[u]A[/u]gain [u]Sh[/u]ell):  "Start" > "All Programs" > "Cygwin" > "Cygwin Terminal."  Next, change to your xmas-icetube source code directory with the [b]cd[/b] ([u]c[/u]hange [u]d[/u]irectory) command:
[code]
$ cd /cygdrive/c/Users/jarchie/Documents/xmas-icetube-master
[/code]
Note that the initial "$" and space above is part of the command prompt.  You don't type that part.  It is displayed on the screen to signify that the shell is ready for you to type a command and press return.  Some shells use a "%" as the command prompt which is why the xmas-icetube installation instructions uses that symbol instead of a "$".

[b]EDIT:[/b]  Again the firmware is in a subdirectory so the previous command would now be "cd /cygdrive/c/Users/jarchie/Documents/xmas-icetube-master/firmware"

Now that you have changed to the source code directory, you may print a directory listing with the [b]ls[/b] ([u]l[/u]i[u]s[/u]t) command.
[code]
$ ls
alarm.c    config.h   gps.c      Makefile  optgen.pl  system.c  usart.c
alarm.h    CREDITS    gps.h      MENUS     piezo.c    system.h  usart.h
buttons.c  display.c  icetube.c  mode.c    piezo.h    time.c
buttons.h  display.h  LICENSE    mode.h    README     time.h
[/code]
To compile the code, use the [b]make[/b] command as described in the installation instructions (step two):
[code]
$ make
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o icetube.o icetube.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  icetube.c > icetube.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o system.o system.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  system.c > system.d
./optgen.pl time | xargs avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o time.o time.c
./optgen.pl time | xargs avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  time.c > time.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o alarm.o alarm.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  alarm.c > alarm.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o piezo.o piezo.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  piezo.c > piezo.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o display.o display.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  display.c > display.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o buttons.o buttons.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  buttons.c > buttons.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o mode.o mode.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  mode.c > mode.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o usart.o usart.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  usart.c > usart.d
avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o gps.o gps.c
avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  gps.c > gps.d
avr-gcc -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o icetube.elf icetube.o system.o time.o alarm.o piezo.o display.o buttons.o mode.o usart.o gps.o
avr-objcopy  -R.eeprom -R.fuse -R.lock -O ihex icetube.elf icetube_flash.hex
avr-objcopy  -j .eeprom -O ihex icetube.elf icetube_eeprom.hex

icetube.elf  :
section    size      addr
.data         8   8388864
.text     22674         0
.bss        106   8388872
.eeprom      58   8454144
.fuse         3   8519680
.lock         1   8585216
Total     22850

[/code]

If you run the [b]ls[/b] command again, you'll notice that there are now a lot more files:
[code]
$ ls
alarm.c    CREDITS    icetube.c           mode.c     README    usart.c
alarm.d    display.c  icetube.d           mode.d     system.c  usart.d
alarm.h    display.d  icetube.elf         mode.h     system.d  usart.h
alarm.o    display.h  icetube.o           mode.o     system.h  usart.o
buttons.c  display.o  icetube_eeprom.hex  optgen.pl  system.o
buttons.d  gps.c      icetube_flash.hex   piezo.c    time.c
buttons.h  gps.d      LICENSE             piezo.d    time.d
buttons.o  gps.h      Makefile            piezo.h    time.h
config.h   gps.o      MENUS               piezo.o    time.o
[/code]

The [b].d[/b] files are used by the [b]Makefile[/b] to improve compilation efficiency; they are not important.  The [b].o[/b] files are the compiled versions of the [b].c[/b] files.  These [b].o[/b] files are linked together to create [b]icetube.elf[/b], a single binary containing the entire firmware.  But the AVR programming utility, [b]avrdude[/b], cannot read the [b]icetube.elf[/b] format, so that file has been converted into two [b].hex[/b] files.  As the name implies, [b]icetube_flash.hex[/b] contains the executable portion of the firmware to be uploaded to flash (program memory).  The [b]icetube_eeprom.hex[/b] file contains the initial EEPROM contents to be uploaded to the EEPROM.  The EEPROM contains data the clock stores even when power is lost, such as the last known time or the various configuration settings.

Well, congratulations!  If you've gotten this far, you've successfully compiled your first firmware.


After you build the USBtinyISP and install the Windows driver according to the [url=http://learn.adafruit.com/usbtinyisp/overview]Adafruit tutorial[/url], you will be able to program chips with xmas-icetube through BASH within the Cygwin Terminal.  As before, you'll need to change to the xmas-icetube directory, and run the [b]make install-fuse[/b], [b]make install[/b], and [b]make install-lock[/b] commands as described in the installation instructions:

[b]EDIT:[/b]  The [b]make install-fuse[/b], [b]make install[/b], and [b]make install-lock[/b] still work as described here, but they are no longer documented in the README and might be deprecated someday.  To fully configure a chip for my firmware, use the single command [b]make install-all[/b] instead of the three commands above.

[code]
$ cd /cygdrive/c/Users/jarchie/Documents/xmas-icetube-master
[/code]

[b]EDIT:[/b]  Again, the firmware is in a subdirectory so the previous command would now be "cd /cygdrive/c/Users/jarchie/Documents/xmas-icetube-master/firmware"

[code]
$ make install-fuse
./optgen.pl time | xargs avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o time.o time.c
./optgen.pl time | xargs avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  time.c > time.d
avr-gcc -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o icetube.elf icetube.o system.o time.o alarm.o piezo.o display.o buttons.o mode.o usart.o gps.o
avr-objcopy  -j.fuse -O ihex icetube.elf icetube_fuse.hex
avrdude -B 4 -P usb -c usbtiny -p atmega328p -u -U lfuse:w:0x62:m -u -U hfuse:w:0xD1:m -u -U efuse:w:0x06:m

avrdude.exe: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude.exe: Device signature = 0x1e950f
avrdude.exe: reading input file "0x62"
avrdude.exe: writing lfuse (1 bytes):

Writing | ################################################## | 100% 0.02s

avrdude.exe: 1 bytes of lfuse written
avrdude.exe: verifying lfuse memory against 0x62:
avrdude.exe: load data lfuse data from input file 0x62:
avrdude.exe: input file 0x62 contains 1 bytes
avrdude.exe: reading on-chip lfuse data:

Reading | ################################################## | 100% 0.02s

avrdude.exe: verifying ...
avrdude.exe: 1 bytes of lfuse verified
avrdude.exe: reading input file "0xD1"
avrdude.exe: writing hfuse (1 bytes):

Writing | ################################################## | 100% 0.02s

avrdude.exe: 1 bytes of hfuse written
avrdude.exe: verifying hfuse memory against 0xD1:
avrdude.exe: load data hfuse data from input file 0xD1:
avrdude.exe: input file 0xD1 contains 1 bytes
avrdude.exe: reading on-chip hfuse data:

Reading | ################################################## | 100% 0.00s

avrdude.exe: verifying ...
avrdude.exe: 1 bytes of hfuse verified
avrdude.exe: reading input file "0x06"
avrdude.exe: writing efuse (1 bytes):

Writing | ################################################## | 100% 0.02s

avrdude.exe: 1 bytes of efuse written
avrdude.exe: verifying efuse memory against 0x06:
avrdude.exe: load data efuse data from input file 0x06:
avrdude.exe: input file 0x06 contains 1 bytes
avrdude.exe: reading on-chip efuse data:

Reading | ################################################## | 100% 0.00s

avrdude.exe: verifying ...
avrdude.exe: 1 bytes of efuse verified

avrdude.exe done.  Thank you.

rm icetube_fuse.hex
[/code]
[code]
$ make install
./optgen.pl time | xargs avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o time.o time.c
./optgen.pl time | xargs avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  time.c > time.d
avr-gcc -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o icetube.elf icetube.o system.o time.o alarm.o piezo.o display.o buttons.o mode.o usart.o gps.o
avr-objcopy  -R.eeprom -R.fuse -R.lock -O ihex icetube.elf icetube_flash.hex
avr-objcopy  -j .eeprom -O ihex icetube.elf icetube_eeprom.hex
avrdude -B 4 -P usb -c usbtiny -p atmega328p   -U flash:w:icetube_flash.hex:i \
                                 -U eeprom:w:icetube_eeprom.hex:i

avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.02s

avrdude: Device signature = 0x1e950f
avrdude: NOTE: FLASH memory has been specified, an erase cycle will be performed
         To disable this feature, specify the -D option.
avrdude: erasing chip
avrdude: reading input file "icetube_flash.hex"
avrdude: writing flash (22682 bytes):

Writing | ################################################## | 100% 7.63s

avrdude: 22682 bytes of flash written
avrdude: verifying flash memory against icetube_flash.hex:
avrdude: load data flash data from input file icetube_flash.hex:
avrdude: input file icetube_flash.hex contains 22682 bytes
avrdude: reading on-chip flash data:

Reading | ################################################## | 100% 6.21s

avrdude: verifying ...
avrdude: 22682 bytes of flash verified
avrdude: reading input file "icetube_eeprom.hex"
avrdude: writing eeprom (58 bytes):

Writing | ################################################## | 100% 0.23s

avrdude: 58 bytes of eeprom written
avrdude: verifying eeprom memory against icetube_eeprom.hex:
avrdude: load data eeprom data from input file icetube_eeprom.hex:
avrdude: input file icetube_eeprom.hex contains 58 bytes
avrdude: reading on-chip eeprom data:

Reading | ################################################## | 100% 0.02s

avrdude: verifying ...
avrdude: 58 bytes of eeprom verified

avrdude done.  Thank you.

[/code]
[code]
$ make install-lock
./optgen.pl time | xargs avr-gcc -c -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o time.o time.c
./optgen.pl time | xargs avr-gcc -MM -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  time.c > time.d
avr-gcc -I. -mmcu=atmega328p -std=gnu99 -Os -Wall -DF_CPU=8000000  -o icetube.elf icetube.o system.o time.o alarm.o piezo.o display.o buttons.o mode.o usart.o gps.o
avr-objcopy  -j.lock -O ihex icetube.elf icetube_lock.hex
avrdude -B 4 -P usb -c usbtiny -p atmega328p -U lock:w:0x2B:m

avrdude.exe: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.02s

avrdude.exe: Device signature = 0x1e950f
avrdude.exe: reading input file "0x2B"
avrdude.exe: writing lock (1 bytes):

Writing | ################################################## | 100% 0.02s

avrdude.exe: 1 bytes of lock written
avrdude.exe: verifying lock memory against 0x2B:
avrdude.exe: load data lock data from input file 0x2B:
avrdude.exe: input file 0x2B contains 1 bytes
avrdude.exe: reading on-chip lock data:

Reading | ################################################## | 100% 0.00s

avrdude.exe: verifying ...
avrdude.exe: 1 bytes of lock verified

avrdude.exe done.  Thank you.

rm icetube_lock.hex
[/code]

Good luck and happy hacking!