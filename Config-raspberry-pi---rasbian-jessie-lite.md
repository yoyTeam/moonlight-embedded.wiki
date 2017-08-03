# installation raspberry pi lite

> config wlan0
+ sudo nano /etc/network/interfaces
+ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
+ sudo wpa_cli reconfigure

> bug ssh
+ sudo rm /etc/ssh/ssh_host_*
+ sudo dpkg-reconfigure openssh-server

> update all system
+ sudo apt update
+ sudo apt list --upgradable
+ sudo apt upgrade
+ sudo reboot

> install pixel desktop
+ sudo apt-get install --no-install-recommends xserver-xorg
+ sudo apt-get install --no-install-recommends xinit
+ sudo apt-get install raspberrypi-ui-mods -y
+ sudo apt-get install lightdm
+ sudo apt install libgl1-mesa-dri
+ sudo reboot

> moonlight deps
+ sudo apt install libssl-dev libopus-dev libasound2-dev libudev-dev libavahi-client-dev libcurl4-openssl-dev libevdev-dev libexpat1-dev libpulse-dev uuid-dev libenet-dev gcc cmake g++ libraspberrypi-dev git

> sensor 
+ mkdir ~/deps && cd ~/deps
+ git clone https://github.com/RTIMULib/RTIMULib2.git
+ cd RTIMULib2/RTIMULib && mkdir build && cd build
+ cmake .. && make -j4 && sudo make install

> cd ~/deps
+ git clone git://git.drogon.net/wiringPi
+ cd wiringPi
+ ./build

> openssl 1.0.2
+ echo "deb http://httpredir.debian.org/debian jessie-backports main contrib non-free" | sudo tee /etc/apt/sources.list.d/jessie-backports.list
+ gpg --keyserver pgpkeys.mit.edu --recv-key 8B48AD6246925553
+ gpg -a --export 8B48AD6246925553 | sudo apt-key add -
+ gpg --keyserver pgpkeys.mit.edu --recv-key 7638D0442B90D010
+ gpg -a --export 7638D0442B90D010 | sudo apt-key add -
+ sudo apt udpate
+ sudo apt-get install -t jessie-backports -y openssl libssl-dev

> if bug "* failed to add service - already in use?"
first disable opengl 3d acceleration
or second step
+ sudo apt update && sudo apt dist-upgrade -y && sudo rpi-update

> set memory split 256
+ sudo raspi-config
+ sudo reboot

> configure mpu 9250
+ sudo apt-get install i2c-tools
+ sudo i2cdetect -y 1
+ sudo nano /etc/modules
+ and add:
+ i2c-dev
+ i2c-bcm2708

+ sudo nano /etc/udev/rules.d/90-i2c.rules
+ and add:
+ KERNEL=="i2c-[0-7]",MODE="0666"

+ sudo vim /boot/config.txt
+ and add:
+ dtparam=i2c1_baudrate=400000

> configuration device screen
+ boot_delay = 3000

+ max_framebuffer_width=1080
+ max_framebuffer_height=1920
+ hdmi_timings=1080 0 118 4 118 1920 0 4 4 3 0 0 0 60 0 152900000 3
+ display_rotate=1
+ hdmi_group=2
+ hdmi_mode=87
+ hdmi_safe=1
+ sudo reboot
