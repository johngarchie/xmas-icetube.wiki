Okay...  the first step is to download and install all the necessary tools.

If you don't already have a good text editor, you'll need one  for editing the various plain-text files.  I recommend [Notepad++](http://notepad-plus-plus.org/) for newbies.  It's free, intuitive, and fairly powerful.

Since Windows does not come with a standard set of Unix/Linux tools, you'll need to install those as well.  I recommend [Cygwin](http://www.cygwin.com/).  When the installer prompts you with a list of packages to install, change the Perl group from "Default" to "Install."  Why?  Both Adafruit's firmware and xmas-icetube use Perl scripts during compilation, and other alternative firmwares probably do the same.

The last set of tools you'll need to install is the GNU GCC AVR software development tools; I recommend [WinAVR](http://sourceforge.net/projects/winavr/files/WinAVR/).


Okay... so you've got all the tools installed.  Time to examine the xmas-icetube package.

Download xmas-icetube from [GitHub](https://github.com/johngarchie/xmas-icetube/) using the "Download ZIP" link, and extract the files to a suitable location.  I usually use **C:\Users\jarchie\Documents\**, and will use that directory here.  Examine the list of files now in **C:\Users\jarchie\Documents\xmas-icetube-master\firmware\**.

The first file you should notice is the plain-text **README** which contains installation instructions and other important information.  The **CREDITS**, **LICENSE**, and **USAGE** files are all plain-text documentation files.

The source code files end in **.c** and **.h**.  Open the main file, **icetube.c**, in Notepad++.  At the top of **icetube.c**, you'll see comment lines starting with "//" which provide human readable descriptions of each **.c** file.  But the compiler needs a more precise description of each **.c** file, and that is what the **.h** files do.  The contents of the **.c** and **.h** files will be mostly unintelligible unless/until you've learned C.  That's completely okay.

The last important file is the **Makefile**.  The **Makefile** automates the compilation process so you can compile the code with one simple command.  Open the **Makefile** and look through it.  Human readable comments start with "#"--not with "//" like in the **.c** and **.h** files.  The first part of the **Makefile** contains a lot of variable definitions.  The second part of the file contains rules for how the computer should compile the firmware.  The contents of the **Makefile** will be mostly unintelligible unless/until you've learned **Makefile** syntax.  That's completely okay.

The remaining **.gitignore** file is not used when compiling or installing the firmware.  It is only used when modifying the firmware and committing those changes to a git repository.


Okay...  so you know what comes in the xmas-icetube package.  Time to modify the configuration to suit your needs.

Open the **README** and view the installation section.  The first step is to edit the **Makefile** and **config.h** as necessary, so open these in files in Notepad++.

In the **Makefile**, look for where the AVRISP and AVRDUDEOPT variables are defined.  Recall that everything after a "#" on each line is a comment.  These variables happen to be already set appropriately for programming with the USBtinyISP, so most users won't actually need to change the **Makefile** at all.

Skim through the **config.h** file.  It's mostly composed of human readable comments describing the different options.  Recall that anything after "//" on each line is a comment.  You may enable or disable different features by commenting and uncommenting the macro definitions.  The defaults are suitable for most users with the Adafruit Ice Tube Clock v1.1, so like the **Makefile**, **config.h** can typically be left as is.

Open the Cygwin Terminal to start BASH (the **B**ourne-**A**gain **Sh**ell):  "Start" > "All Programs" > "Cygwin" > "Cygwin Terminal."  Next, change to your xmas-icetube source code directory with the **cd** (**c**hange **d**irectory) command:

    $ cd /cygdrive/c/Users/jarchie/Documents/xmas-icetube-master/firmware/

Note that the initial "$" and space above is part of the command prompt.  You don't type that part.  It is displayed on the screen to signify that the shell is ready for you to type a command and press return.  Some shells use a "%" as the command prompt which is why the xmas-icetube installation instructions uses that symbol instead of a "$".

Now that you have changed to the source code directory, you may print a directory listing with the **ls** (**l**i**s**t) command.

    $ ls

To compile the code, use the **make** command as described in the installation instructions (step two):

    $ make

If you run the **ls** command again, you'll notice that there are now a lot more files:

    $ ls

The **.d** files are used by the **Makefile** to improve compilation efficiency; they are not important.  The **.o** files are the compiled versions of the **.c** files.  These **.o** files are linked together to create **icetube.elf**, a single binary containing the entire firmware.  But the AVR programming utility, **avrdude**, cannot read the **icetube.elf** format, so that file has been converted into two **.hex** files.  As the name implies, **icetube_flash.hex** contains the executable portion of the firmware to be uploaded to flash (program memory).  The **icetube_eeprom.hex** file contains the initial EEPROM contents to be uploaded to the EEPROM.  The EEPROM contains data the clock stores even when power is lost, such as the last known time or the various configuration settings.

Well, congratulations!  If you've gotten this far, you've successfully compiled your first firmware.


After you build the USBtinyISP and install the Windows driver according to the [Adafruit tutorial](http://learn.adafruit.com/usbtinyisp/overview), you will be able to program chips with xmas-icetube through BASH within the Cygwin Terminal.  Attach the programer exactly as described in step 3 of the **README** installation instructions.  And finally, open the Cygwin Terminal, change to the xmas-icetube directory, and run the **make install-all** command (step 4):

    $ cd /cygdrive/c/Users/jarchie/Documents/xmas-icetube-master/firmware/
    $ make install-all

With luck, the clock will have beeped after successful programming, and you may now begin using the firmware.  For information about clock usage, see the [**USAGE**](https://github.com/johngarchie/xmas-icetube/blob/master/firmware/USAGE) file.

Good luck and happy hacking!