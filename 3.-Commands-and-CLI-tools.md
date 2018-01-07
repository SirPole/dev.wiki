If you altered your PATH, as specified on [Installation page](Installation), you now have access to these commands.

# Docker control
- **dcup** - Starts containers in the background.
    - **-i** - Starts and presents you with interactive shell
- **dcstop** - Stops containers
- **dcdown** - Stops and removes containers.
- **dcpull** - Pulls newer containers, if available.

# Database
- **importdb** - Imports `.sql` file to _database_ container.
    - `importdb path/to/db.sql` - Imports SQL file, which has CREATE DATABASE/USE combo.
    - `importdb myDatabase path/to/db.sql` Imports SQL file to existing database.

# Tools
- **composer** - Starts composer in _web_ container.
- **node** - Starts node.js in _web_ container.
- **npm** - Starts npm in _web_ container.
- **php** - Starts php in _web_ container.
- **ncu** - [npm-check-updates](https://www.npmjs.com/package/npm-check-updates) looks up updates for packages defined in package.json.
- **sass-lint** - [sass-lint](https://www.npmjs.com/package/sass-lint) Useful for linting sass/scss [inside phpstorm](https://plugins.jetbrains.com/plugin/8171-sass-lint)
- **tldr** - [tldr](http://tldr.sh/) Simplified man pages for commands you don't remember.
