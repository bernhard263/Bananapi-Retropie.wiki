# Installation

## Download and flash Armbian
Go to the Armbian Bananapi archive: https://dl.armbian.com/_old/bananapi/archive/

Download the following image file: [Armbian_5.90_Bananapi_Ubuntu_xenial_default_3.4.113_desktop.7z](https://dl.armbian.com/_old/bananapi/archive/Armbian_5.90_Bananapi_Ubuntu_xenial_default_3.4.113_desktop.7z)

Here's a [backup](https://drive.google.com/drive/folders/1cABSB3XWRT2sWBDMQp1nFw05XDM1nvG2?usp=sharing) of the image, just in case it is deleted from the Armbian archive.

To install it, unzip the archive and write the .img file to an SD card. You can use the Etcher tool for that: https://www.balena.io/etcher/

Do not update the kernel after you installed the image! The old 3.4.113 kernel is the only kernel that works with the Mali graphics drivers from these instructions. Updating the kernel will break the graphics driver components.

## Setup Armbian
Start Armbian, set up your users and passwords, then reboot to expand the file system.

### Disable Desktop
After the first reboot, the desktop becomes enabled. As RetroPie cannot be run from a desktop system, only from the command line, we need to disable it. Type

````
armbian-config
````

Then select "System > Desktop" and disable the desktop.

### Analog TV output
If you have an old CRT TV and need analog output, this is a good time to enable it. Go to "Fexedit" from the System menu and change the values in the [disp_init] section:
````
screen0_output_type = 2
screen0_output_mode = 11 for PAL, 14 for NTSC
````
Press TAB to jump from the text area to the save button. More information about display configuration is available at http://linux-sunxi.org/Fex_Guide#disp_init_configuration

## Setup the Mali drivers
Next, we need to install the Mali binary driver: https://linux-sunxi.org/Mali_binary_driver

The Mali linux kernel driver is already preinstalled in Armbian, but we still need the Mali binary GL driver. The following steps are necessary:
### Install UMP
````
apt-get -y install libtool

git clone https://github.com/linux-sunxi/libump.git
cd libump

autoreconf -i
./configure --prefix=/usr
make
make install
````
### Install the Mali binary driver
````
cd ~
git clone --recursive https://github.com/linux-sunxi/sunxi-mali.git
cd sunxi-mali
make config
````
At this point, make sure it says
``MALI_EGL_TYPE ?= framebuffer``
in the config output. If it says "x11" instead of "framebuffer", edit the config.mk file with a text editor and change it.

Then proceed to install the Mali driver binaries:
````
make install
````

## Download patches
Next, we need to download a few additional files from this repository. We need the updated GLES header files and some patches to make the RetroPie installer work on this system.

First, switch to your regular user account:
````
su - username
````

Then, download the files from the repository:
````
git clone --depth 1 https://github.com/bernhard263/Bananapi-Retropie.git
````

## Fix OpenGLES headers
The Mali driver installs a very old version of the OpenGLES header files. They will not work with modern software, so we need to update them. The old files could be deleted, but to be safe, we will just rename them for now.

````
sudo mv /usr/include/GLES/gl.h /usr/include/GLES/gl.h.old
sudo mv /usr/include/GLES/glext.h /usr/include/GLES/glext.h.old
sudo mv /usr/include/GLES2/gl2.h /usr/include/GLES2/gl2.h.old
sudo mv /usr/include/GLES2/gl2ext.h /usr/include/GLES2/gl2ext.h.old
````
Next, we need to install the libgles2-mesa-dev package. RetroPie needs this package, but installing it will overwrite the GLES2 header files that we're going to install next. This will not be an issue in most cases, but could, in theory, cause problems if these GLES2 headers are a different revision from the GLES1 headers that we manually install. The solution is to install the package now, prevent it from being updated and then manually overwrite the headers with our version.
````
sudo apt-get -y install libgles2-mesa-dev
sudo apt-mark hold libgles2-mesa-dev
sudo cp -r ~/Bananapi-Retropie/gles-headers/* /usr/include/
````

For reference, the header files are also available here: https://www.khronos.org/registry/OpenGL/index_es.php#headers

## Install RetroPie
To install RetroPie, first double check that you are logged in with your regular user account, not as root:
````
su - username
````
If you install RetroPie as root, this could later cause problems with read and write permissions, for example, controller configurations can't be saved and the ROM folders can't be read.

First, we need to download the official RetroPie installer:
````
git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git
````

Before we start the installer, it needs to be patched because it will not run properly on this Armbian system.
````
patch RetroPie-Setup/scriptmodules/system.sh < Bananapi-Retropie/retropie-patches/system.sh.patch
patch RetroPie-Setup/scriptmodules/helpers.sh < Bananapi-Retropie/retropie-patches/helpers.sh.patch
````

Install some missing dependencies (emulationstation needs these to compile in the next step):

````
sudo apt-get install -y libboost-system-dev libboost-filesystem-dev libboost-date-time-dev libboost-locale-dev
````

Finally, we are ready to install RetroPie.

````
cd RetroPie-Setup
sudo ./retropie_setup.sh
````

The popup message about the Ubuntu version not being supported can be ignored.

In the installer, you could choose "Basic Install" to install the base system and all emulators, however, this will take 6-8 hours on the Banana Pi to complete. To quickly check if everything's working, I recommend doing the following instead:

Choose "Manage Packages->Core" and choose to install all core packages. This should "only" take about 1-2 hours. When it's done, exit the RetroPie setup and follow the next steps.

### Solve Mali GL driver conflict
After you have successfully installed the packages, there is one last thing that needs to be done: Some preinstalled libraries conflict with the Mali binary driver and prevent it from being run. Retropie will not be able to start at present. To solve this, we simply hide these libraries to prevent them from being loaded:

````
sudo mv /usr/lib/arm-linux-gnueabihf/mesa-egl/ /usr/lib/arm-linux-gnueabihf/.mesa-egl/
sudo mv /usr/lib/arm-linux-gnueabihf/mali-egl/ /usr/lib/arm-linux-gnueabihf/.mali-egl/
sudo apt-mark hold libgles2-mesa-dev libegl1-mesa-dev libgles2-mesa libegl1-mesa
````

The "apt-mark hold" command will prevent the conflicting packages from being updated or reinstalled. Do not actually remove them because a lot of software depends on these packages. We just hide their content to make it seem as if they're still there.

### Prevent Retroarch password prompt
Whenever you need to configure Retroarch settings, it will ask for your user password. The problem is that this password prompt is invisible when you are using a framebuffer driver, because the RetroPie interface is drawn over the linux console. This makes it look as if the system froze, when in fact it's just asking for your password in the background. You can see this password prompt if you connect to your Pi over SSH, but otherwise, you have to connect a keyboard, blindly type your password and press enter.

To solve this problem, you need to enable no-password sudo mode for your user account:

````
sudo visudo
````
Then change the line
````%sudo   ALL=(ALL:ALL) ALL````
to
````%sudo   ALL=(ALL:ALL) NOPASSWD:ALL````

Then press CTRL+X and type "y" to save and exit.

### Test emulationstation
Now, try running emulationstation with the following command:

````
emulationstation
````

If you get an error message that emulationstation can't be run as root, remember to switch to your regular user account first:
````
su - username
````
If you see the emulationstation controller setup screen, the installation was successful. There isn't much else to do here, because we have not yet installed any emulators and games. You can now exit and run
````
sudo ./retropie_setup.sh
````
again to download and install some emulator packages ("Manage Packages > Main"). I would suggest not to install all emulator packages at once, because this takes a very long time (about 6 hours). Instead, install just one or two emulators for now to confirm that everything is working. When it's done, exit the installer and install some ROMs - either upload them over a network share (see the Samba ROM share section below), or directly copy them to your RetroPie roms folder located at ``~/RetroPie/roms/``. Then run emulationstation again and if everything went well, you can start playing!

### Fix audio driver high CPU load
Finally, I suggest switching the audio driver from "alsa" to "alsathread" in the Retroarch options. The "alsa" driver causes high CPU usage, sometimes up to 30% on my Banana Pi. It is caused by the pulseaudio process and might be a bug. This makes it impossible to run some of the more demanding emulators at full speed (Snes9x for example).

To change it, run emulationstation, select "Retropie" from the menu, then select "Retroarch" to open the Retroarch settings. From here, choose "Settings > Drivers > Audio > alsa" and change it to "alsathread". After that, it's important to save your configuration by going back to the Retroarch main menu, then "Configuration File > Save settings", then exit Retroarch. You can always check your CPU usage using the "top" command by opening an SSH session while emulationstation is running.

## Additional configuration


### Updated drivers
This guide uses the Mali driver version r3p0, but there are two updated versions of the driver available:

r3p2: https://github.com/ssvb/linux-sunxi/tree/20140116-mali-r3p2-01rel2/drivers/gpu/mali_r3p2-01rel2

r6p2: https://github.com/mripard/sunxi-mali/tree/master/r6p2

The updated drivers should, in theory, perform better because they use both cores of the Mali GPU, while the old r3p0 driver uses just one. However, when I tested these drivers, I found that they had no performance benefit at all, in fact, they performed about 10-20% worse in graphically intensive games. I tested three N64 games, F-Zero X, Wipeout 64 and Goldeneye 007, and the results were as follows:


F-Zero X: r3p0: 54 fps, r3p2/r6p2: 47 fps

Wipeout 64: r3p0: 25 fps, r3p2/r6p2: 22 fps

Goldeneye 007: r3p0: 13 fps, r3p2/r6p2: 10 fps


My explanation would be that emulation is very CPU intensive and CPU power is the limiting factor on the Banana Pi, so the additional graphics cores have no benefit. When looking for differences between these drivers, I found that the old driver uses the deprecated UMP kernel driver while the new drivers use the Linux dma-buf API. To rule out that this made a difference, I tried to compile the old driver with UMP support disabled, but sadly, I could not find a working source code for it. It would have been interesting to see how the drivers compared if they used the same memory API. 

### Samba ROM share
Here is how to enable the Samba shares to upload ROMs to your Banana Pi: Run the Retropie setup again, and from the menu choose "Configuration > Samba > Install Samba shares". The ROM folder is located at ``~/RetroPie/roms`` and the Samba share is ``\\bananapi\roms``.

### Error about missing systems
If, when trying to run emulationstation, you get an error about missing systems (es_systems.cfg file), despite having at least one emulator and ROM installed, you can try to delete the emulationstation "es_systems.cfg" file from your home folder:
````
rm ~/.emulationstation/es_systems.cfg
````
This makes Emulationstation use the automatically updated RetroPie systems file instead. If you don't do this, you have to manually add all installed emulators to your "es_systems.cfg" file before you can run any games. If it still doesn't work after deleting the file, the most probable cause is that you have installed RetroPie as root user. Uninstall all RetroPie files and install it again as regular user.

### Flickering screen issue
If your screen is flickering and tearing in emulationstation and the games, it could be caused by a conflict in the UMP libraries. First, uninstall all UMP libraries from your system:
````
sudo find /usr/lib/ -name "libUMP*" -delete
````
Then reinstall the correct library by repeating the UMP section of the Mali driver install instructions above.