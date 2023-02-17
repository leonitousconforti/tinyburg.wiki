Tinyburg supports the following configuration options:

```js
const defaultConfig: TTConfig = {
    // Where to retrieve save game data from
    nimblebitHost: "https://sync.nimblebit.com",

    // If you know your playerSs, then you are authenticated as your playerSs is required in every request
    // If you do not know your playerSs, provide the cloudEmail linked to your account and the burnBot
    // will determine you playerId playerSs combo
    authenticated: false,

    // Proxy options
    proxy: {
        useProxy: true,
        address: "https://authproxy.tinyburg.app",
    },

    // This burn bot is needed to determine your playerId and playerSs combo
    burnBot: {
        playerId: "9GTYN",
        playerSs: "89f9b90b-4e1e-4b48-af56-df39da7b17a7",
    },

    // Your player information
    player: {
        playerId: "",
        playerSs: "",
        playerEmail: "",
    },
};
```

The playerId and playerEmail fields are required for the library to function properly and can be found in the cloud sync menu of the settings. The playerSs (player secret salt) field can be left empty on application startup, but will need to be set either from a config file or through [Authentication](Authentication.md) before using any endpoints.

### Loading a config

Either pass a config object like the one above to the library.

```js
const tinyburg = require('tinyburg').fromConfig({ ... });
```

or load a saved config from a .json file or db.

```js
const config = require("./tinyburgrc.json");
const tinyburg = require("tinyburg").fromConfig(config);
```

### Using without a configuration

Pass your playerId and player email

```js
const tinyburg = require("tinyburg").fromPlayerIdPlayerEmail("ASD12", "you@example.com");
```

or pass your playerId, player email, and playerSs

```js
const tinyburg = require("tinyburg").fromPlayerIdPlayerEmail("ASD12", "you@example.com", "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx");
```

additionally, if you know your playerId and playerSs then you do not have to provide your cloud sync email

```js
const tinyburg = require("tinyburg").fromPlayerIdPlayerEmail("ASD12", null, "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx");
```
