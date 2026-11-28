# TryHackMe: Computer Types

**Status:** Completed
**Date completed:** November 28, 2026
**Path:** Pre-Security / Computer Fundamentals
**Room:** [Computer Types](https://tryhackme.com/room/computertypes)

## Goal
A beginner room on the different types of computers, from laptops and desktops to the tiny chips inside everyday devices such as a coffee machine.

## What the room covers
The room teaches how to identify and distinguish computers you use directly and ones you use indirectly, and why each type is built the way it is.

- **Laptop and desktop:** portable everyday computing versus sustained performance at a fixed location.
- **Workstation:** a computer built for precision and reliability on professional work, rather than general use.
- **Server:** a computer that usually has no dedicated screen or keyboard and provides services to many users over a network.
- **Smartphone and tablet:** pocket-sized and touch-first computers, with a focus on battery life, connectivity, and a larger touch screen.
- **IoT devices and embedded computers:** single-purpose network-connected devices (such as a smart doorbell or thermostat), and computers built into another device (such as a coffee machine or automatic door) that may run without anyone noticing them.
- **Design trade-offs:** why there is no single "best" computer. Mobility, cooling, battery life, reliability, cost, and purpose all shape the design. The room also includes an interactive exercise classifying computer types. Prompts, flags, and answers are not posted here.

## What I learned
- A computer is not only something with a screen and a keyboard. Servers, IoT devices, and embedded chips are computers too, even when they are out of sight.
- Different types exist because of trade-offs: a laptop cannot cool and perform like a desktop, and a server is built to stay up and serve many users, not for someone to sit in front of it.
- IoT devices are network-connected by design. Embedded computers may not be connected at all; they just do one job inside the machine.

## Why it matters for security
You cannot protect only the machines people sit at. Servers, phones, and the computers inside everyday devices can all be part of a network or a critical process. Knowing what each type is for, and whether it is meant to be portable, always-on, or quietly embedded, is a foundation for thinking about what you are defending and how it can be reached.

## How it maps to Security+
- Asset inventory: knowing the types of systems in an environment, including ones without a screen
- IoT and embedded devices as part of the attack surface
- Availability and reliability trade-offs in how servers and other systems are designed
