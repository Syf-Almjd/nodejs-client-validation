# nodejs-client-validation

**A minimal Express service that tells a mobile or web client whether its app name is on an allow-list.**

[![Node.js](https://img.shields.io/badge/node-%E2%89%A518-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express 5](https://img.shields.io/badge/express-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/nodejs-client-validation)](https://github.com/Syf-Almjd/nodejs-client-validation/commits/main)

> Small utility project. It is a deliberately tiny reference backend, not a full authentication system: the check is a name lookup, not a secret.

## What it does

Client apps (for example a Flutter app using the author's [`dart_secure`](https://github.com/Syf-Almjd/dart_secure) package, as the repository description suggests) can call one endpoint with their application name. The server compares it to a comma-separated allow-list from the environment and answers `true` or `false`. Every request is written to an `access.log` file.

## Features

- Single endpoint: `POST /api/validate-app/:appName`
- Allow-list configured through the `ALLOWED_APPS` environment variable
- Request logging to `access.log` in Apache "combined" format (`morgan`)
- Routes/controllers separation, in a few files

## Architecture

```mermaid
sequenceDiagram
    participant C as Client app
    participant S as Express server.js
    participant R as routes/appRoutes.js
    participant H as controllers/appController.js
    C->>S: POST /api/validate-app/:appName
    S->>S: morgan writes access.log
    S->>R: mounted under /api
    R->>H: validateApp
    H->>H: appName in ALLOWED_APPS ?
    H-->>C: 200 {"isAppVaild": true | false}
```

## Tech stack

| Area | Technology |
|---|---|
| Runtime | Node.js (CommonJS) |
| Framework | Express 5 |
| Config | dotenv |
| Logging | morgan |

## Project structure

```text
.
├── server.js                  # Express app, logging, route mounting
├── routes/appRoutes.js        # POST /validate-app/:appName
├── controllers/appController.js  # allow-list check
├── .env.example               # sample ALLOWED_APPS
└── package.json
```

## Getting started

Prerequisites: Node.js and npm.

```bash
git clone https://github.com/Syf-Almjd/nodejs-client-validation.git
cd nodejs-client-validation
npm install
cp .env.example .env     # then edit ALLOWED_APPS
node server.js           # listens on PORT, default 4030
```

Configuration (`.env`):

| Variable | Default | Meaning |
|---|---|---|
| `ALLOWED_APPS` | none (required) | Comma-separated allowed names, no spaces, e.g. `myappname,anotherapp` |
| `PORT` | `4030` | Port to listen on |

If `ALLOWED_APPS` is not set, the validation request fails with a server error, so set it before starting.

## API

### `POST /api/validate-app/:appName`

Always answers HTTP 200; the boolean in the body is the result. (The key is spelled `isAppVaild` in the code; clients must use that spelling.)

```bash
curl -X POST http://localhost:4030/api/validate-app/myappname
# {"isAppVaild":true}

curl -X POST http://localhost:4030/api/validate-app/unknown-app
# {"isAppVaild":false}
```

`GET /` returns the plain text `Backend server is running.`

## Status

Small utility project, kept simple. There are no automated tests yet (`npm test` is a placeholder), no authentication on the endpoint, and no rate limiting.

## Author

Built by **Saif Almajd**, full-stack and AI engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd).
