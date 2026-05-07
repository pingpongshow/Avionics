# EIS Module

## Purpose

The `EIS` module is the dedicated `Engine Information System` node.

It owns engine probes and fuel-totalizer state, then publishes normalized engine data over `CAN FD`.

## Responsibilities

- RPM
- manifold pressure
- oil pressure
- oil temperature
- fuel flow
- fuel quantity per tank
- bus voltage / current
- `CHT` per cylinder
- `EGT` per cylinder
- caution/warning evaluation against configured ranges

## Directory Layout

- [hardware.md](hardware.md)
- [software.md](software.md)
- [interfaces.md](interfaces.md)
- [firmware/CMakeLists.txt](firmware/CMakeLists.txt)

