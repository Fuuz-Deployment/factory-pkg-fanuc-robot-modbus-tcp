# Factory Sim FANUC Robot (Modbus TCP) Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **FANUC robot (Modbus TCP)**
simulator (`modbus-fanuc-robot`), which is [Part 1, Factory Sim FANUC Robot (Modbus TCP)](https://marketplace.fuuz.com/apps/factory-sim-fanuc-robot-modbus-tcp) and runs in Docker on your own computer.

A FANUC R-30iB Plus robot controller (SNPX, Modbus TCP) running pick-and-place. Robot status, UOP signals and alarms.

The package adds 1 device, 6 device subscriptions, 3 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim FANUC Robot (Modbus TCP)](https://marketplace.fuuz.com/apps/factory-sim-fanuc-robot-modbus-tcp): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim FANUC Robot (Modbus TCP)@1.3.2.fuuz](Plant%20Sim%20FANUC%20Robot%20(Modbus%20TCP)@1.3.2.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **FANUC Robot Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsRobotModbus
- Screens: Plant Sim FANUC Robot Dashboard
- Routes: FANUC Robot Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsRobotModbusLive
- Roles: Plant Simulators
- Device subscriptions: 6

Version 1.3.2. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
