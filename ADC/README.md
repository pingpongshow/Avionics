# ADC Module

## Purpose

The `ADC` module is the `Air Data Computer / AHRS` node.

It owns:

- pitot/static sensing
- altitude / VSI
- airspeed
- optional `AOA`
- `IMU` attitude estimation

and publishes normalized flight data over `CAN FD`.

## Directory Layout

- [hardware.md](hardware.md)
- [software.md](software.md)
- [interfaces.md](interfaces.md)
- [firmware/CMakeLists.txt](firmware/CMakeLists.txt)

