# Rollup Screeps Plugin

## Install

```sh
npm install --save-dev rollup-plugin-screeps-world

```

## Usage

In `rollup.config.js`

```js
import screeps from "rollup-plugin-screeps-world";

...

export default {
  ...
  sourcemap: true, // If set to true your source maps will be made screeps friendly and uploaded

  plugins: [
    ...
    screeps()
  ]
}

```

### Config File

rollup-plugin-screeps-world needs your screeps username/password and the server to upload to.

It support both old JSON config file and the new YAML unified credentials file.

Branch default to `auto`. rollup-plugin-screeps-world will use your current git branch as the name of the branch on screeps. It can be overridden with `screeps({ branch: 'my-branch' })` or the environment variable `$SCREEPS_BRANCH`.

#### YAML Unified Credentials File

The [screeps unified credentials file](https://github.com/screepers/screepers-standards/blob/master/SS3-Unified_Credentials_File.md), as used by [screeps-api](https://github.com/screepers/node-screeps-api) is a standardized way to store your screeps server credentials.

Example `.screeps.yaml` config file:

```
servers:
  main:
    host: screeps.com
    secure: true
    token: '00000000-0a0a-0a00-000a-a0000a0000a0'
  private:
    host: 127.0.0.1
    port: 21025
    secure: false
    username: bob
    password: password123
```

Target server default to `main`, it can be selected with `screeps({ server: 'my-server' })` or the environment variable `$SCREEPS_SERVER`.

### JSON backward compatible File

Example `screeps.json` config file:

```json
{
  "email": "you@domain.tld",
  "password": "pass",
  "protocol": "https",
  "hostname": "screeps.com",
  "port": 443,
  "path": "/",
  "branch": "auto"
}

```

This old config can be loaded from a file with `screeps({ configFile: './screeps.json' })` or directly as JS value with `screeps({ config: { "email": ... } })`.
