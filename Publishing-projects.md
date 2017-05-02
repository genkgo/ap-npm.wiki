Publishing projects to ap-npm can be done using the following command:
```
npm publish --registry=http(s)://hostname:port`
```

We recommended to add this line to your package.json of your project:
```
"publishConfig": {
    "registry": http(s)://hostname:port
}
```
This automatically sets the registry to your ap-npm instance when running npm publish and prevents accidentally publishing your project to `https://registry.npmjs.org/`