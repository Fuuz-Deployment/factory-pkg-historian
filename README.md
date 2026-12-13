# Factory Sim Historian Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **plant historian (QuestDB)**
simulator (`historian`), which is [Part 1, Factory Sim Historian](https://marketplace.fuuz.com/apps/factory-sim-historian) and runs in Docker on your own computer.

A QuestDB historian holding four weeks of history from three of the plants. Read history from and write values to an on-premise historian. Bootcamp course 4.

The package adds 1 device and 6 data flows to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim Historian](https://marketplace.fuuz.com/apps/factory-sim-historian): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Historian@0.1.0.fuuz](Plant%20Sim%20Historian@0.1.0.fuuz) from this repo.
5. Run its flows from **Data Flows**, or call them from your own flows, screens or the API. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: sims: plant historian (QuestDB REST, HTTP Client)
- Data flows: simsHistorianTags, simsHistorianHistory, simsHistorianLatest, simsHistorianEvents, simsHistorianQuery, simsHistorianWrite

Version 0.1.0. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
