# Test — GSM Make Call (Arduino + SIM800L)

A minimal test sketch that **places a voice call via a SIM800L** module — the dial (ATD) building block for GSM projects.

---

## What it does

Initializes a SIM800L over SoftwareSerial and dials a number (ATD) to confirm the modem and SIM can make calls.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| GSM | SIM800L (`SoftwareSerial`, pins 24/22), ATD dialing |

## Project structure

```
Test_GSM_Make_Call.ino   SIM800L make-call test
```

## Getting started

1. Open in Arduino IDE; wire the SIM800L with adequate power.
2. Set the number to dial and upload.

## Notes

- Set your own number before use.

---

© MwarandusLab. All rights reserved.
