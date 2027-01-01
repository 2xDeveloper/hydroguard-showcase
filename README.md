# HydroGuard

Sensors that clamp onto a home's pipes and call out which spot is leaking, before anyone cuts open a wall.

![Three screens of the HydroGuard iPhone app: the home simulator, picking a kit, and a leak marked on a 3D view of a house](docs/app.jpg)

*Screens from the app's built-in demo. The house and the leak are simulated.*

This page shows what the product does. The source code and the way it finds a leak are private while it is in development.

## Why

A small leak behind a wall can run for a long time before anyone sees it. Finding it often means opening walls and guessing. HydroGuard is meant to point to the right spot first, so a plumber opens one small section.

## Results so far

- 9 out of 9 correct in blind tests on a copper pipe test bench, after it was taught six leaks
- Names one of those leaks live in under 10 seconds

These are bench results. It has not been proven in a real house yet, and that is the next step.

## What's in it

- **The sensors:** small devices that clamp onto a pipe, with their own firmware
- **The iPhone app:** sensor status, leak alerts, and a 3D view of the house that you can turn
- **A home simulator:** pick a kit and see how it would look in a house
- **The server:** passes sensor updates and alerts to the phone

I built the sensors, the firmware and the iPhone app. I work on it with two plumbers and another developer.

## Built with

ESP32, C++, Python, TypeScript, React Native, Cloudflare Workers

## Status

In development, January 2027. Not for sale yet.

Copyright 2027 the HydroGuard team. All rights reserved.
