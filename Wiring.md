# Resources

- [FIRST Robot Wiring Guide](https://ftc-resources.firstinspires.org/ftc/team/robot-wires)
- [Game Manual 0 Wiring Guide](https://gm0.org/en/latest/docs/power-and-electronics/wiring.html)
- [Common Wiring Failures](https://www.youtube.com/watch?v=7cNAS4TRyOs)
- [Beginners Guide to Wiring Robots](https://www.youtube.com/watch?v=vTWrPpdZegQ)

# Naming Guide
## Port
- if it is on the Expansion Hub start with an "X"
- then put the Abbreviation for the port Type
  - Servos are S
  - Motors are M
  - Encoders are E
  - I2C stays as I2C
  - Analog is A
  - Digital is D
  - 5v Power(ones next two the servo ports) are 5V
  - Battery is Batt
  - UART stays UART
- Finally put the number of the port at the end

## Description
- Put in the name of the port without being abbreviated  

## Device
- Put in an abbreviation or acronym for the device.
- This will be on a piece of tape so keep it short

## Name
- put in whatever you want to name the device, make sure it says what the device is and what side it is.

**Please note that the names here are not necessarily the ones used in the code.**
# Robot Pinout

[GoBilda BioBuzz FTC Starter Bot Wiring Diagram](https://cdn11.bigcommerce.com/s-x56mtydx1w/images/stencil/original/products/2511/17058/2026-2027-FTC-StarterBot-Product-Insight-1__45364.1789230533.png?c=1)

[Control Hub User Manual](https://revrobotics.ca/content/docs/REV-31-1595-UM.pdf) - See pinout on page 4

| Port | Description | Device | Name |
| ---- | ----------- | ------ | ---- |
| Batt | Battery | Batt | Battery / Power Switch |
| M0 | Motor 0 | RM | Right Drive Motor |
| E0 | Motor 0 Encoder | RE | Right Drive Motor Encoder |
| M1 | Motor 1 | LM | Left Drive Motor |
| E1 | Motor 1 Encoder | LE | Left Drive Motor Encoder |
| M2 | Motor 2 | IM | Intake Motor |
| E2 | Motor 2 Encoder | IE | Intake Motor Encoder|
| M3 | Motor 3 | FM | Flywheel Motor |
| E3 | Motor 3 Encoder | FE | Flywheel Motor Encoder |
| S1 | Servo 1 | LIS | Left Intake Servo |
| S3 | Servo 3 | FF | Flywheel Feeder |
| S5 | Servo 5 | RIF | Right Intake Feeder |


## Mecanum Starter

| Port | Description | Device | Name |
| ---- | ----------- | ------ | ---- |
| Batt | Battery | Batt | Battery / Power Switch |
| M0 | Motor 0 | LFD | Left Front Drive Motor |
| E0 | Motor 0 Encoder | LFE | Left Front Drive Motor Encoder |
| M1 | Motor 1 | LBD | Left Back Drive Motor |
| E1 | Motor 1 Encoder | LBE | Left Back Drive Motor Encoder |
| M2 | Motor 2 | RFD | Right Front Drive Motor |
| E2 | Motor 2 Encoder | RFE | Right Front Drive Motor Encoder |
| M3 | Motor 3 | RBD | Right Back Drive Motor |
| M3 | Motor 3 Encoder | RBE | Right Back Drive Motor Encoder |
| S0 | Servo 0 | LTS | Left Transfer Servo |
| S1 | Servo 1 | LIS | Left Intake Servo |
| S3 | Servo 3 | LFS | Left Feeder Servo |
| XM0 | Expansion Hub Motor 0 | FW | Flywheel Motor |
| XE0 | Expansion Hub Motor 0 Encoder | FWE | Flywheel Motor Encoder |
| XM2 | Expansion Hub Motor 2 | IM | Intake Motor |
| XE2 | Expansion Hub Motor 2 Encoder | IE | Intake Motor Encoder |
| XS0 | Expansion Hub Servo 0 | RTS | Right Transfer Servo |
| XS1 | Expansion Hub Servo 1 | RIF | Right Intake Servo |
| XS3 | Expansion Hub Servo 3 | RFS | Right Feeder Servo |


