# Migration Guide

## Upgrading to 2.0.0
Upgrading from `1.x.x` to `2.x.x` requires some manual steps to get it working.

### Prerequisites
1. Upgrade `NodeJS >= v12` and `npm >= v6`
2. Make sure to upgrade any other services you are using to `>= v0.0.2`, because of the upgrade to latest `socket.io`, it will only accept connections from clients of newer version
    * [bot](https://github.com/kcapp/bot/releases/tag/v0.0.2)
    * [enhancements](https://github.com/kcapp/enhancements/releases/tag/v0.0.2)
    * [sio-client](https://github.com/kcapp/kcapp-sio-client/releases/tag/v0.0.2)
    * [announcer](https://github.com/kcapp/announcer/releases/tag/v0.0.2)
    * [smartboard](https://github.com/kcapp/smartboard/releases/tag/v0.0.2)
3. Apply latest [database migrations](https://github.com/kcapp/database/tree/v2.0.0#apply-new-migrations)

### Steps
1. Pull latest changes
2. Remove old `node_modules`
```bash
    rm -rf node_modules
```
3. Install dependencies
```bash
    npm install
```
4. Remove any old generated `Marko` templates from previous versions. If this step is not done you will see an error like
`Error: Cannot find module 'marko/src/html'` when trying to start.
```bash
    find src/ -name "*.marko.js" -type f -delete
```
5. Run the new version like before!
```bash
    DEBUG=kcapp* npm run <env>
```