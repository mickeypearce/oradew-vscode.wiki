## Welcome to the oradew-vscode how-to!

### 1. How to add DB objects from another schema to existing project?

- First add new schema user to "users" property in `dbconfig.json`...

* Then you can run `create` command (`Oradew: Create Source from DB`) which creates files from DB objects for all users in your project, including the newly added schema, but at the same time it will overwrite also the existing schema object. Maybe you don't like that...

* You can be more specific with `--file` parameter. For example, to add only objects from HR schema, run from CLI:

```bash
> oradew create --file ./src/HR/*
```

The `--file` parameter can be a file path or a glob. If not specified `"source.input"` value is used from `dbconfig.json` (`"./src/**/*.sql"` by default).
