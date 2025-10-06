**# Configure workspace**

**# Enable environment**

activate_zephyr
export BOARD_ROOT=$PWD

**# How to compile**

#INIT ENV export ZEPHYR_BASE=~/zephyrproject/zephyr source ~/zephyrproject/.venv/bin/activate



west build -p auto -b chessboard_l431_v1

west build -p always -b chessboard_l431_v1




west build -p always -b arduino_uno_r4_wifi

west build -p always -b nucleo_g474re west build -p auto -b nucleo_g474re

west build -p always -b nucleo_g474re -t dt

#CONFIG

west build -b arduino_uno_r4_wifi -t menuconfig

#UTILS west boards

#UPGRADING

cd $ZEPHYR_BASE git pull west update west packages pip --install

python -m serial.tools.miniterm /dev/ttyACM0 115200
