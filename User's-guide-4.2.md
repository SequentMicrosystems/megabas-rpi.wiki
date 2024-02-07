## General Description

![IMG_2024](https://github.com/SequentMicrosystems/megabas-rpi/assets/16224602/632a6772-5671-4905-93a4-7ef5ab194a79)

The second generation of our Building Automation Card brings to the Raspberry Pi platform all the
inputs and outputs required for Building Automation Systems. Stackable to 8 levels, the card works with
all Raspberry Pi versions, from Zero to 5.

Two of the Raspberry Pi’s GPIO pins are used for I2C communication. Another pin is allocated for the
interrupt handler, leaving 23 GPIO pins available for the user.

Eight universal inputs, individually selectable, let you read 0-10V signals, count contact closures, or
measure temperatures using 1K or 10K thermistors. Four 0-10V programmable outputs can control light
dimmers or other industrial devices. Four 24VAC TRIAC outputs can control AC relays or heating and
cooling equipment. LED indicators show status of all outputs. An RS485/MODBUS ports permit almost
unlimited expandability. Last but not least, a new 1-WIRE port can be used to read the temperature
from up to 32 DS18B20 sensors.

TVS diodes on all inputs protect the card for external ESD. On-board resettable fuse protects it from
accidental shorts. A single 24V AC or DC power source supplies also 5V/3A for Raspberry Pi.


## Features

- Eight jumper settable universal, analog/digital inputs
    - 0-10V Inputs **or**
    - Contact Closure Counter Inputs **or**
    - 1K/10K Temperature Sensor Inputs
- Four 0-10V Outputs
- Four TRIAC Outputs with 1A/48VAC drivers
- Four General Purpose LED's
- RS485/MODBUS port
- Real time clock with battery backup
- On-board push-button
- 1-WIRE interface
- TVS protection on all inputs
- On-board Hardware Watchdog
- 24VAC/DC power supply

All inputs and outputs use pluggable connectors which permit easy wiring access when multiple cards
are stacked. Up to eight Building Automation Cards can be stacked on top of one Raspberry Pi. The cards
share a serial I2C bus using only two of the Raspberry Pi's GPIO pins to manage all eight cards.

The four general purpose LED's can be associated with the analog inputs or other controlled processes.
An on-board push button can be programmed to cut inputs, override outputs or shut down the
Raspberry Pi.


## What's in Your Kit

1. Building Automation Card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/07fa4656-778f-422f-8339-f9627997c819)

2. Mounting hardware
    - Four M2.5x19mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/f08f05a9-ca57-4c5a-b2fa-4c869790a94a)

3. Two jumpers

> You do not need the jumpers when using only one Building Automation Card. See the STACK LEVEL
JUMPERS section if you plan to use multiple cards.

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/d04eedf6-7dde-4387-92be-5d11f45f7332)

4. All the required female mating connectors

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/ff117f39-9e00-47db-a368-6a7286210c27)


## Quick Start-up Guide

1. Plug your Building Automation Card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/megabas-rpi.git
cd megabas-rpi
megabas-rpi$ sudo make install
```
4. Run the software:
```bash
megabas
```
> The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/814dd666-d249-4767-b2c6-8d0820157dec)

Four General Purpose LEDs can be controlled in the software. The LEDs can be activated to show the
status of any input, output or external process.


## Stack Level Jumpers

The left three positions of the connector J3 are used to select the stack level of the card:

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/4308119d-b4ff-4352-89d8-ce2183480517)


## Input Selection Jumpers

The eight universal inputs can be individually jumper selected to read 0-10V, 1K or 10K thermistors or
contact closure/event counters. The maximum frequency of event counters is 100 Hz.

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/6ee397d9-1ef9-4464-b636-0397a4202aeb)


## RS-485/Modbus Communication

The Building Automation Card contains a standard RS485 transceiver which can be accessed both by the
local processor and by Raspberry Pi. The desired configuration is set from three bypass jumpers on
configuration connector J3.

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/d8abd79d-0b0e-4753-992b-3f04b77dcfc8)

If jumpers are installed, Raspberry Pi can communicate with any device with an RS485 interface. In this
configuration the Building Automation Card is a passive bridge which implements only the hardware
levels required by the RS485 protocol. To use this configuration, you need to tell the local processor to
release control of the RS485 bus:

```bash
megabas 0 wcfgmb 0 0 0 0
```

If jumpers are removed, the card operates as MODBUS slave and implements the MODBUS RTU
protocol. Any MODBUS master can access all the card's inputs, and set all the outputs using standard
MODBUS commands. A detailed list of commands implemented can be found on GitHub:

https://github.com/SequentMicrosystems/megabas-rpi/blob/master/Modbus.md

In both configurations the local processor needs to be programmed to release (jumpers installed) or
control (jumpers removed) the RS485 signals. See the command line online help for further information.


## 1-Wire Interface

A standard 1-Wire interface shares the 5 pin connector with the RS-485 port. 5V power and ground pins
are also available.


![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/baa2ba5b-ac50-4a5d-8bda-56af783509e4)


## Raspberry Pi Header

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/21774b18-aed1-4b6e-b3e7-9b4b26b09e9f)

## Power Requirements

The Building Automation Card requires an external 24VDC/AC regulated power supply. Power is supplied
to the board through the dedicated connector in the upper right corner (see BOARD LAYOUT). The
boards accepts either a DC or AC power source. If a DC power source is used, polarity is not important.

A local 5V regulator supplies up to 3A power to the Raspberry Pi, and a 3.3V regulator powers the digital
circuits. Isolated DC-DC converters are used to power the relays.

```diff
-We recommend using only the 23VDC/AC power supply
-to power the raspberry pi card
```

If multiple Building Automation Cards are stacked on top of each other, we recommend using a single
24VDC/AC power supply to power all the cards. The user must split the cable and run the wires to each
card.

**POWER CONSUMPTION:**

- 50 mA @ +24V

## Universal Inputs

The Building Automation Card has eight universal inputs which can be jumper selected to measure 0-
10V signals, 1K or 10K thermistors or contact closure/event counters up to 100Hz.

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/5adbc241-4de0-46f6-a2a6-65660adb6ddf)

> 0-10V Inputs Configuration

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/387bf62c-8351-48b2-9665-30c72ec2c51c)

> Event Counter/Contact Closure Configuration

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/45d29c69-4a14-4749-baea-f9ed3782f96b)

> Temperature Measurement Configuration with 1K Thermistors

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/685741b3-0496-4290-837b-3f81754a8797)

> Temperature Measurement Configuration with 10K Thermistors

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/52e84c31-1772-4fff-bb16-9a54bdd7b1d9)

> 0-10V Outputs Configuration. Max Load = 10mA

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/cc8f0252-dac0-4341-a3a1-aed234de0388)

> Triac Outputs Configuration. Max Load = 1A


## Hardware Watchdog

The Building Automation Card contains a built-in hardware watchdog which will guarantee that your
mission-critical project will continue running even if the Raspberry Pi software hangs up. After power up
the watchdog is disabled, and it becomes active after it receives the first reset.

The default timeout is 120 seconds. Once activated, if it does not receive a reset from Raspberry Pi
within 2 minutes, the watchdog cuts the power and restores it after 10 seconds.

The Raspberry Pi needs to issue a reset command on the I2C port before the timer on the watchdog
expires. The timer period after power up and the active timer period can be set from the command line.
The number of resets is stored in flash and can be accessed or cleared from the command line. All the
watchdog commands are described by the online help function.

## Analog Inputs/Outputs Calibration

All the analog inputs and outputs are calibrated at the factory, but firmware commands permit the user
to re-calibrate the board, or to calibrate it to better precision. All inputs and outputs are calibrated in
two points; select the two points as close as possible to the two ends of scale. To calibrate the inputs,
the user must provide analog signals. (Example: to calibrate 0-10V inputs, the user must provide a 10V
adjustable power supply). To calibrate the outputs, the user must issue a command to set the output to
a desired value, measure the result and issue the calibration command to store the value.

The values are stored in flash and the input curve is assumed to be linear. If a mistake is made during
calibration by typing the wrong command, a RESET command can be used to reset all the channels in the
corresponding group to factory values. After RESET the calibration can be restarted.

The board can be calibrated without a source of analog signals, by calibrating first the outputs and then
routing the calibrated outputs to corresponding inputs. The following commands are available for
calibration:

**Calibrate 0-10V Inputs**:
```bash
megabas <id> cuin <channel> <value>
```

**Reset Calibration of 0-10V Inputs**:
```bash
megabas <id> rcuin
```

**Calibrate 10K Inputs**:
```bash
megabas <id> cresin <channel> <value>
```

**Reset 10K Inputs**:
```bash
megabas <id> rcresin
```

**Calibrate 0-10V Outputs**:
```bash
megabas <id> cuout <channel> <value>
```

**Store Calibrated Value in Flash**:
```bash
megabas <id> alta_comanda <channel> <actual_value>
```

**Reset Calibration of 0-10V Outputs**:
```bash
megabas <id> rcuout
```

## Hardware Specifications:

**On Board Resettable Fuse**: 1A

**0-10V Inputs**:

- Maximum Input Voltage: 12V
- Input Impedance: 20KΩ
- Resolution: 12 bits
- Sample rate: tbd

**Contac Closure Inputs**:

- Maximum count frequency: 100 Hz

**0-10V Outputs**:

- Minimum Output Load: 1KΩ
- Resolution: 13 BITS

**Triac Outputs**:

- Maximum Output Current: 1A
- Maximum Output Voltage: 120V

## Linearity Over Full Scale

Analog inputs are processed using 12 bit A/D converters internal to the on-board processor. The inputs
are sampled at 675 Hz.

Analog outputs are PWM synthesized using 16 bit timers. PWM values range from 0 to 4,800.

All inputs and outputs are calibrated at test time at the end points and values are stored in flash.

After calibration we checked the linearity over full scale and obtained the following results:


|  Channel  | Max Error |   %   |
|-----------|-----------|-------|
| 0-10V IN  |    15μV   | 0.15% |
| 0-10V OUT |    10μV   | 0.1%  |


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/f8afa0c3-1208-4d50-961d-77f4480d23a8)


## Software Setup

1. Have your Raspberry Pi ready with the latest OS.

2. Enable I2C communication:

```bash
sudo raspi-config
```

![2023-12-04_19-56](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/9d883c0b-9eb9-4902-ad96-d86923c84aef)

![2023-12-04_19-57](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/b8744097-1821-44a4-ba3f-3cfb5255c7c2)

![2023-12-04_19-58](https://github.com/SequentMicrosystems/ioplus-rpi/assets/63238534/49451b08-fef6-4bb4-95df-2ae1f0ce5b5c)

2. Install CLI from github:

```bash
cd
git clone https://github.com/SequentMicrosystems/megabas-rpi.git
cd megabas-rpi
sudo make install
```

3. Run the software:
```bash
megabas
```
> The program will respond with a list of available commands.

- After installing the software, you can update it to the latest version with the commands:

```bash
cd ~/megabas-rpi
git pull
sudo make install
```


## Errata

The silkscreen of the Version 4.2 of the Building Automation Card has an error on the function of the DIP switches for selecting the input type. The correct silkscreen is shown below. It applies to each of the eight analog/digital inputs on the left side of the board.

![image](https://github.com/SequentMicrosystems/megabas-rpi/assets/63238534/f4d4a069-d51a-4af1-8504-f8c744c7be1a)