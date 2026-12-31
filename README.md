# Point-Detector

MicroPython code for an ESP32 dartboard that uses ten ultrasonic sensors to find where each dart lands and sends the result to a game server over Wi-Fi.

## Setup

1. Copy `wifi_config_example.py` to `wifi_config.py`.
2. Put your Wi-Fi network name and password in `wifi_config.py`.
3. Upload all the `.py` files to the ESP32 (for example with Pymakr).

`wifi_config.py` is listed in `.gitignore`, so your credentials stay on your machine and the board, and never get committed.
