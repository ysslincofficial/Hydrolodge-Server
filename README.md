# Hydro Lodge Server

This repository contains a local-development Node.js/Express backend for the Hydro Lodge app, using SQLite for application data. It is a separate prototype component, not a production service; the [project overview](https://github.com/ysslincofficial/Hydro-Lodge) describes the broader project and component status.

## Run locally

Requirements are Node.js 24.14.0 and npm 11.9.0, as recorded in `package.json` and `.nvmrc`.

```sh
npm ci
npm start
```

On startup, the server asks for the WordPress host (press Enter to use `localhost/wordpress`), initializes the SQLite database, and asks whether to seed test data. Seeding may initialize/reset data; choose carefully if preserving a local database matters. The server listens on port 3000.

The repository also includes `RunServer.bat` and `Install.bat`. Prefer the commands above: `Install.bat` runs `npm audit fix --force`, which may change dependency versions beyond the lockfile.

## Scope

The server connects user, growing-unit, plant, and WordPress article controllers. It is a supporting code repository, not a production deployment or an integrated sensor service. Review configuration, data handling, and security before exposing it beyond local development.

## What support enables

Support helps us improve and test the local Hydro Lodge API and its account, growing-unit, plant, and article flows. This development backend is not a production service, and the sensor work is not integrated into it.

We share what is working, what remains experimental, and what we are working toward.

**[Sponsor YSSL on GitHub Sponsors](https://github.com/sponsors/ysslincofficial)** to support our company-level work. For partnership inquiries or other support arrangements, contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
## License

Original Hydro Lodge project materials are governed by the single [Hydro Lodge project MIT License](https://github.com/ysslincofficial/Hydro-Lodge-App/blob/main/LICENSE). The license applies to materials YSSL Inc. owns or is authorized to license; third-party software and materials remain subject to their own terms.
