**# Configure workspace**

**# Enable environment**

cd <chess_board_project_path>
activate_zephyr

**# How to compile**

west build -p auto -b chessboard_l431_v1

west build -p always -b chessboard_l431_v1

Old unsuported boards:

_west build -p always -b arduino_uno_r4_wifi_

_west build -p always -b nucleo_g474re west build -p auto -b nucleo_g474re_

_west build -p always -b nucleo_g474re -t dt_

**# Try new configs with menuconfig**

west build -b chessboard_l431_v1-t menuconfig

**# UPGRADING Zephyr distribution**

cd $ZEPHYR_BASE git pull west update west packages pip --install

python -m serial.tools.miniterm /dev/ttyACM0 115200
