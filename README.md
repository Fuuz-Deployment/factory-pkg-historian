# Factory Sim Historian Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **plant historian (InfluxDB)**
simulator (`historian`), which is [Part 1, Factory Sim Historian](https://marketplace.fuuz.com/apps/factory-sim-historian) and runs on your own computer in the fuuz-sim app.

An InfluxDB 3 Core historian holding a day of 1-minute history from three of the plants. Read history from and write values to an on-premise historian. Bootcamp course 4.

The package adds 1 device and 6 data flows to your tenant, bound to the Fuuz device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) pairs as `sims-gateway`.
The device reaches the historian's InfluxDB HTTP API at `http://host.docker.internal:9124` (the gateway runs in
Docker on the same computer as the simulator).

## Install

1. Install the fuuz-sim app (Factory Simulation Suite) for Windows, macOS or Linux once: it runs the simulators and
   the shared Fuuz device gateway.
2. Turn on the simulator, [Factory Sim Historian](https://marketplace.fuuz.com/apps/factory-sim-historian), in the
   app's setup wizard or dashboard.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Historian@0.2.0.fuuz](Plant%20Sim%20Historian@0.2.0.fuuz) from this repo.
5. Run its flows from **Data Flows**, or call them from your own flows, screens or the API.

## What's inside

- Devices: sims: plant historian (InfluxDB 3 HTTP API, HTTP Client), `http://host.docker.internal:9124`, no logon
- Data flows: simsHistorianTags, simsHistorianHistory, simsHistorianLatest, simsHistorianEvents, simsHistorianQuery, simsHistorianWrite

The flows' source and tests are in [factory-sim-historian](https://github.com/Fuuz-Deployment/factory-sim-historian)
(`fuuz/`). Version 0.2.0. For development, demos and training, not for production use.
