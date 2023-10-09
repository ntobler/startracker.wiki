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
STM32...
Cortex-M4 with FPU for fast floating point calculations
### Battery charging and management
?
### USB-C connector
MOLEX 105450-0101
### 9DOF IMU
InvenSense ICM-20948
### Stepper motor driver
Texas Instruments DRV8833 dual 1.5A H-bridge
### Connectors for motors and periphery
JST XH 2.54mm
