---
title: Team Block Diagram
---

## Introduction

A block diagram is an organized way to relate different parts of a system in a way that clearly delineates the purpose and structure between and within the component systems, and it can be worked on concurrently. Featured below is the block diagram for the HeatSmith device, demonstrating the general form of the two main components: the heat/humidity/light sensor(s), and the DC motor. The block diagram's sections separate components based on their relationship to the microcontroller, with the left section featuring the components that feed data into the microcontroller and the right section featuring components that receive data from the microcontroller. Omitted are marginal/debug features such as a debug LED, all of which are featured in the HeatSmith team members' individual schematics. The diagram is otherwise feature-complete, and completely fulfills our product requirements by both gathering, processing, and displaying environmental data.
Given the small size of our team, communications and design processes were fairly peer-to-peer; wherein concerns would be openly aired over issues and all members of the team were free to respond and attempt to resolve the issue in question. Over the course of the development process, our team has engaged in this iterative design process five notable times, in no particular order:
 - Where our team was forced to use jumper-wires to route around burnt or otherwise dysfunctional trace(s)
 - Where our team had to redesign our communication protocol due to issues with interfacing via UART.
 - Where our team made the decision to pivot from an OLED screen to display temperature data to a DC motor for our actuator.
 - Where our team lost a member, and so responsibilities had to be rapidly readjusted to match with our new reality.
 - Where our team's PCBs arrived late and with defects, limiting us to one physical prototyping iteration that had to be physically remedied. 


## Images
<img src="https://raw.githubusercontent.com/EGR304-2026-F-106/EGR304-2026-F-2026.github.io/refs/heads/main/docs/image/newblockdiagram.png"></img>


## References


