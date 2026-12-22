# All in One Arduino Robot

An Arduino car with four ways to drive it: remote buttons, voice, line following and obstacle avoiding. Includes the Arduino sketch and a web page that connects over Bluetooth.

**Web controller:** https://shafin2954.github.io/rccRobotics/ (needs a browser with Web Bluetooth, such as Chrome, and a BLE module like the HM-10)
**Android app:** https://shafin2954.github.io/allinone/

## Hardware and pins

| Part | Pins |
|---|---|
| L298 motor driver | enA 9, in1 2, in2 3, in3 4, in4 5, enB 11 |
| Servo (turns the distance sensor) | 6 |
| Arm servo | 13 |
| IR line sensors | right 8, left 7 |
| Ultrasonic sensor | echo A0, trigger A1 |
| IR remote receiver | A5 |
| Bluetooth module | RX 0, TX 1 (unplug it while uploading) |

## Set up

1. Install the `IRremote` library in the Arduino IDE.
2. Upload `allInOne.ino`.
3. Open the web controller or the Android app and connect.

## Commands the sketch understands

| Byte | Action |
|---|---|
| 1 to 5 | forward, back, left, right, stop |
| 6, 7, 8 | voice: left, right, salute |
| 8, 9, 10 | mode: manual, line following, obstacle avoiding |
| above 20 | set the speed |

**Known mismatch:** the web page sends the text characters `1`, `2` and `3`, while the sketch expects the byte values above. The two need to be matched before the web buttons select the right mode.
