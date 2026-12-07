# Module 18: IoT and OT Hacking

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** September 2026

Found exposed IoT devices with search tools, analyzed MQTT traffic and replayed CAN bus messages against a simulated vehicle.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Find exposed IoT and SCADA devices | Whois, Google Hacking Database, Shodan | Screenshot |
| 2.1 | Capture and analyze MQTT traffic | MQTT broker, IoT simulator, Wireshark | Screenshot |
| 3.1 | Replay CAN bus traffic | can-utils, ICSim | Screenshot |

## Results

- Built a working MQTT test environment and inspected publish and ping messages in Wireshark.
- Set up a virtual CAN interface, logged traffic from the ICSim simulator and replayed it to control the simulated car.

## Skills demonstrated

IoT/OT reconnaissance, Protocol analysis (MQTT, CAN), Replay attacks

## Defender's takeaway

Keep IoT and OT off the internet, segment them, and authenticate MQTT clients.

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 3 screenshots</summary>

**Lab 1.1:** Find exposed IoT and SCADA devices

![Lab 1.1: Find exposed IoT and SCADA devices](images/lab1-task1.webp)

**Lab 2.1:** Capture and analyze MQTT traffic

![Lab 2.1: Capture and analyze MQTT traffic](images/lab2-task1.webp)

**Lab 3.1:** Replay CAN bus traffic

![Lab 3.1: Replay CAN bus traffic](images/lab3-task1.webp)

</details>

[Back to all modules](../../README.md)
