## Download and flash Armbian
Go to the Armbian Bananapi archive: https://dl.armbian.com/_old/bananapi/archive/

Download and flash the following image to an SD card: [Armbian_5.90_Bananapi_Ubuntu_xenial_default_3.4.113_desktop.7z](https://dl.armbian.com/_old/bananapi/archive/Armbian_5.90_Bananapi_Ubuntu_xenial_default_3.4.113_desktop.7z)

## Disable Desktop
Retropie cannot be run from a desktop system, only from the command line. Type
`armbian-config`
Select System->Desktop and disable the Desktop.

## Setup the Mali drivers
Instructions on how to install the Mali drivers are available at https://linux-sunxi.org/Mali_binary_driver
The Mali kernel driver is already installed in Armbian, so only the following steps are necessary:
### Install UMP
````
cd ~
git clone https://github.com/linux-sunxi/libump.git
cd libump
apt-get install libtool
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
In the config output. If it says "x11" instead of "framebuffer", edit the config.mk file with a text editor and change it.

Then install the Mali driver binaries:
``make install``

## Install RetroPie
The official RetroPie installer is available here: https://github.com/RetroPie/RetroPie-Setup
Here is how to install it on the Banana Pi:

````
cd ~
git clone --depth=1 https://github.com/RetroPie/RetroPie-Setup.git
````

Before we start the installer, it needs to be patched because it will not run properly on this Armbian system.
````
git clone 