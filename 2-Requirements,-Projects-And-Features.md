## General Requirements

- git & IDE (e.g. vscode)
- Node 18+ LTS
- Npm 9+ (npm i -g npm@latest `to update`)
- For Windows, **integrate bash shell to cmd shell** (when installing git), or use git-bash
- Docker

## Projects & Features

This Project
- es-labs.org website and documentation:
  - [https://github.com/es-labs/es-labs.github.io]()

Companion Projects:
- Backend Template & Sample App:
  - [https://github.com/es-labs/express-template]()
  - CORS, proxy middleware, helmet, error handling, logging, OpenAPI
  - Knex, MongoDb, Relational DB data example, migration, seed, GraphQL, Redis
  - Webpush & FCM push notification, Sendgrid email, Nexmo SMS, Telegram
  - AgendaJS (changing) message queue
  - Unit Test & Integration Test
  - startup/shutdown
  - config tables for generic table crud (t4t)
  - Simple frontend to test backend features
    - GraphQL, File uploads, Signed URL file upload to GCP Storage, websockets, SSE, webworkers
    - JWT using RSA, JWT refresh token, token in HttpOnly cookies, GA OTP, role SAML, OIDC
    - Github OAuth2 login (setup - https://www.sohamkamani.com/blog/javascript/2018-06-24-oauth-with-node-js)
    - Fido & Webauthn
    - Push Notification (Webpush & FCM)
  - Vue 3 SPA no bundler + Bulma
    - signed uploads, recaptcha, **Web component table, form & CRUD backend** (files to note)
    - @es-labs/esm/t4t.js: handle backend CRUD API<
    - @es-labs/t4t-fe.js: frontend operations to interact with t4t.js
    - @es-labs/t4t-validate.js: validation used by both front and backend
    - @es-labs/esm/bwc-table.js: used to display table
    - @es-labs/esm/bwc-t4t-form.js: form generated from table configurations
    - vue-nobundler/views/ui1.js: autcomplete, combobox, file upload example
    - vue-nobundler/views/ui2.js: table example
    - vue-nobundler/views/ui3.js: form example (with connection to backend)
    - vue-nobundler/views/ui4.js: table and form example (with connection to backend)
- Frontend Template & Sample App:
  - [https://github.com/es-labs/vue-antd-template]()
- Reusable Components:
  - [https://github.com/es-labs/jscommon]()
    - reusable CJS and ESM codes
    - tools such as DBdeploy
- Python:
  - [https://github.com/ais-one/favv]() some of the API backend implemented in Python FastAPI
  - streamlit componennt examples

