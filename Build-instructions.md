### Prerequisites:
* gcc-arm-none-eabi-4.7.4-2013q2 (https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/arduino/gcc-arm-none-eabi-4.7.4-2013q2-linux32.tar.gz)
* perl-5.20.3 (perlbrew install perl-5.20.3 | perlbrew switch perl-5.20.3)
* u-boot-tools

### Build:
1. export ARCH=arm
2. export SUBARCH=arm
3. export CROSS_COMPILE=arm-none-eabi-
4. make imx6s_ntx_android_defconfig
5. make uImage
6. make modules