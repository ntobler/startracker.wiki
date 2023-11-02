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

## Component selection for individual functions
### STM32
__Proposed:__  
STM32F401CBU6 Cortex-M4 128k Flash 64k RAM  
STM32F411CCU6 Cortex-M4 256k Flash 128k RAM
### Battery charging and management
?
### USB-C connector
MOLEX 105450-0101
### 9DOF IMU
__Proposed:__  
InvenSense ICM-20948
### Stepper motor driver
- Texas Instruments DRV8833 dual 1.5A H-bridge
- Allegro A4988
- Trinamics TMC220X/TMC2224
### Connectors for motors and periphery
JST XH 2.5mm
