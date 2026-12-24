# Overview
Hydro Lodge Server is a Node.js and Express backend prototype for Hydro Lodge. It provides application request handling, local SQLite database management and connections to supporting WordPress content.

## Purpose
The server provides backend services for:
- User account management.
- Growing-unit and plant records.
- Plant-type information.
- Access to supporting WordPress articles and content.

## Relationship to Other Projects
Hydro Lodge Server is part of the software development supporting Hydro Lodge, within the Physical pillar of [YSSL Inc.](https://github.com/ysslincofficial/YSSL-Inc-Official). It supports the [Hydro Lodge App](https://github.com/ysslincofficial/Hydro-Lodge-App), with the [Hydro Lodge General Repo](https://github.com/ysslincofficial/Hydrolodge-General-Repo) documenting the draft API structure. Sensor integration remains future development.

## Repository Contents
Supporting development is organized across:
- [Hydro Lodge](https://github.com/ysslincofficial/Hydro-Lodge): Central project overview and growing-system development.
- [Hydro Lodge App](https://github.com/ysslincofficial/Hydro-Lodge-App): Companion application.
- [Hydro Lodge Sensor](https://github.com/ysslincofficial/Hydro-Lodge-Sensor): Experimental EIT measurement and reconstruction.
- [Hydro Lodge General](https://github.com/ysslincofficial/Hydrolodge-General-Repo): Draft OpenAPI description of planned server endpoints.
- [Hydro Lodge WordPress](https://github.com/ysslincofficial/HydroLodge-WordPress): Website development materials.
- [Hydro Lodge WordPress Database](https://github.com/ysslincofficial/Hydrolodge-WordPress-Database): Database-related files.

## Setup and Running
**Requirements:** Install Git, Node.js 24.14.0 and npm 11.9.0. Open a terminal and clone the repository:
```bash
git clone https://github.com/ysslincofficial/Hydrolodge-Server.git
cd Hydrolodge-Server
```
Install the dependencies from the included lockfile:
```bash
npm ci
```
Start the backend:
```bash
npm start
```
The server will ask for the WordPress host. Press Enter to use `localhost/wordpress`, or enter the host for your WordPress installation. It will then initialize the local SQLite database and ask whether to initialize/reset and seed it with test data. Enter `y` or `yes` to confirm; press Enter to skip. **Seeding may initialize or reset database data, so do not confirm if you need to preserve existing local data.** Once initialization finishes, the server listens on port `3000`. Open `http://localhost:3000/` in a browser to check that it responds with `HydroLodge server is running`. Use Ctrl+C in the terminal to stop it. Do not use `Install.bat` as the default installation method; it runs `npm audit fix --force`, which can change dependency versions.

## Development Status
The repository contains a runnable local backend prototype with Express controllers, SQLite database initialization and application data operations. Test-data generation and initialization are development workflows. The API and database work remain incomplete, and the server is not a production deployment or fully integrated Hydro Lodge system. Sensor functionality is not yet connected.

## Development Direction
Further development focuses on completing and validating API endpoints, refining database structure and data management, aligning the server with the App and draft API specification, and eventually supporting sensor-data integration.

## Licensing
Original Hydro Lodge materials owned by or authorized for licensing by YSSL Inc. are governed by the [Hydro Lodge MIT License](https://github.com/ysslincofficial/Hydro-Lodge-App/blob/main/LICENSE). Third-party materials remain subject to their respective terms.

## Support
Support helps advance backend development, database management, application integration and the wider Hydro Lodge system.

[Support YSSL Inc. on GitHub Sponsors](https://github.com/sponsors/ysslincofficial) or contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
