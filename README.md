# Networked Sensor Monitor has moved to STM32 Sensor Lab

**[Open the combined project](https://github.com/RohitPatel97/stm32-networked-sensor-system)** · [Gateway quick start](https://github.com/RohitPatel97/stm32-networked-sensor-system/tree/main/gateway) · [Migration guide](https://github.com/RohitPatel97/stm32-networked-sensor-system/blob/main/docs/MIGRATION.md)

The Python monitor, FreeRTOS firmware, UART protocol and dashboard now live
in one repository. The monitor's Git history is part of the combined project.
Use the new repository for fixes, issues and contributions.

## Run the current monitor

From a fresh virtual environment with Python 3.11 or newer, run the following.

```sh
git clone https://github.com/RohitPatel97/stm32-networked-sensor-system.git
cd stm32-networked-sensor-system
python -m pip install -e "./gateway[dev]"
python -m sensor_monitor serve
```

Open [the dashboard](http://127.0.0.1:8000). The Python simulator works
without a board. The [firmware walkthrough](https://github.com/RohitPatel97/stm32-networked-sensor-system#trace-a-reading-through-c-and-python)
uses the same gateway and dashboard with a compiled C source.

## Reproduce the standalone release

The [last standalone revision](https://github.com/RohitPatel97/networked-embedded-sensor-monitor/tree/7e10f10945025b43b2ba4f6ad3ebc0749ae100c1)
and [original reference](REFERENCE.md) remain available here. The standalone
package and the current gateway both expose `sensor_monitor`. Use separate
environments to avoid mixing them.
