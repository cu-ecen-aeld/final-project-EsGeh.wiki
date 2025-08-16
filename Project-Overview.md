# House Automation Proof of Concept

# Overview

The goal of this project is to create an embedded device that receives data from sensors, makes this data available to user-space processes and sends signals to other devices depending on incoming data.
The long-term aim is to build a system capable of measuring daylight through a daylight sensor automatically open/close the curtain depending on the measured light intensity based on rules which can be defined by the user.
The higher level goal of this project is to practice writing Linux device drivers to access specific hardware and apply common tools and practices for embedded systems.
The work is split into several goals, of which only the *Minimum Goal* is considered a requirement for this course. The *Advanced Goal* is optional and the *Long-Term Goal* is not expected to be realized as part of this course, due to limitations of time.

![System Block Diagram](https://github.com/cu-ecen-aeld/final-project-EsGeh/blob/main/doc/imgs/block_diagram.svg)

## Minimum Goal

- MCU receives incoming data from sensors: At least 1 light sensor
- Kernel module & user space library make sensor data accessible to user space programs
- Provide a web GUI that displays sensor data

## Advanced Goal

- MCU sends signals depending on the input data that can be used to trigger other devices: At least light an LED as a proof of concept
- GUI enables the user to control when output signals should be triggered based on the sensor data

## Long-Term Goal / Outlook

Leverage the system to realize a useful household application, such as: measuring daylight through a daylight sensor to automatically close the curtain on sundown.
This requires building custom hardware and is not considered a requirement for this course.

# Target Build System

The Project uses [buildroot](https://buildroot.org/).

# Hardware Platform

- MCU: For sake of simplicity, I am using the [Raspberry Pi Model 4 B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/).
This MCU Platform is by any means overdimensioned, but is well established, has a huge community and brings all necessary components.
I consider this project a prototype, which may be ported to some other more efficient platform later.
- Light Sensor: The project uses the [TSL25911](https://www.waveshare.com/wiki/TSL25911_Light_Sensor)

# Open Source Projects Used

Any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments: N/A

# Previously Discussed Content

Any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis: N/A

# New Content

New content I plan to cover with my assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class:

- Kernel module for an I2C device
- High-level user-space services such as a web server and GUI

# Shared Material

Any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others: N/A

# Source Code Organization

- [wiki page](https://github.com/cu-ecen-aeld/final-project-EsGeh/wiki/Project-Overview): documentation
- [main repository](https://github.com/house-automation-proof-of-concept/final-project-assignment-house-automation-poc): repo that holds the source code for the project
- [course repository](https://github.com/cu-ecen-aeld/final-project-EsGeh): a stub that serves as an entry point for the grading procedure of this course
- [project schedule page](https://github.com/orgs/house-automation-proof-of-concept/projects/2)

(TODO) The kernel module + library for sensor data will be hosted at some repository yet to be created.

# Group Overview

## Team project members

- [EsGeh](https://github.com/EsGeh): All planning and implementation is done by myself

# Schedule Page

The project schedule is to be found at [project schedule page](https://github.com/orgs/house-automation-proof-of-concept/projects/2).