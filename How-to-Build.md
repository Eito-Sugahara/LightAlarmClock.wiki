# Requirements

- PlatformIO installed

# Setup

1. Clone the repository and enter the project directory:

``` bash
git clone https://github.com/Eito-Sugahara/LightAlarmClock.git
cd LightAlarmClock
```

2. Configure the serial port in "platformio.ini":
   
   Windows: Find the COM port in Device Manager (e.g., "COM3").
   
   Linux: Run "ls /dev" to identify the device (typically "/dev/ttyACM0" on Debian-based systems).

3. Set the "port" value in "platformio.ini" to the identified port.

4. Upload the firmware:

``` bash
pio run -t upload
```

5. Firmware upload complete.