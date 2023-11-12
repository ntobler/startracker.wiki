This portion of the wiki is dedicated to the electronics and PCB development.

## Hardware requirements:
- Raspberry Pi Zero 2 W
- STM32 Microcontroller mainly for motor control
- 3 stepper motor drivers
- Powered with preferably one 18650 Li-Ion battery
- Battery management and protection
- USB-C for charging and maybe debug UART
- 9DOF inertial measurement unit (Gyro+Accel+Compass)
- red/yellow OLED display for UI
- Buttons and/or switches for UI and power
- Preferably all components soldered with JLC assembly

## Component selection for individual functions
### STM32
- STM32F411CCU6 Cortex-M4 256k Flash 128k RAM
### Battery charging and management
- Same as Cats Ground Station https://www.catsystems.io/ground-station-1
### Supply for raspi and motors
- RT4812GJ8F 2A Synchronous Boost converter (1x for rpi)  
- MT3540-F23 1.5A Boost converter 2.5V-28V (for motors)
### USB-C connector
- MOLEX 105450-0101
### 9DOF IMU
- MPU-9250
### Buttons, Switches and Display
- D-pad with one separate button for operation  
- Powerswitch maybe via power mosfet (inrush!)  
- I2C and 3.3V for display on JST connector
### Stepper motor driver
- Trinamics TMC2208
### Connectors for motors and periphery
- JST XH 2.5mm

## JLCPCB Order parameters for circuit board
### 1.6mm
### 4-Layer
### board stackup JLC04161H-3313 (only used for USB, so not hugely important)