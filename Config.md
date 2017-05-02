## Example of host-folder setup
```
[host-folder]
├── config.json
├── db
├── storage
└── auth.js
```

Use the following template to create your config.json file.
Storage is a subdirectory of workDir.

**Notes:** 
- The path to the auth-adapter is not a sub-path. 
- If you are going to use Docker then leave the workDir at `"/apnpm"` and [mount a folder from your host filesystem](https://github.com/genkgo/ap-npm/wiki/Using-Docker).

## Template
```
{
  "workDir": "/apnpm",

  "storage": {
    "directory": "/storage"
  },
  "port": 4444,
  "hostname": "localhost",
  "auth": {
    "adapter": "/auth/json-db",
    "users": {
      "canPublish": true,
      "canAccess": true
    },
    "register": true,
    "public": false,
    "remove": true
  },

  "ssl": {
    "enabled": true,
    "key": "/ssl/sslkey.key",
    "cert": "/ssl/sslcert.crt"
  }
}
```