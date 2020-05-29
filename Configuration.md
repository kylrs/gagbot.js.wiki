# Configuring GaGBot


## Selecting Modules

GaGBot uses modules to dynamically enable content, to help server owners customise and extend their implementation of the bot with ease.

The `modules` field in `config.json` can be used to specify a list of modules to load. They will be loaded from the filesystem in the order provided. This means that modules that others depend on should come first, and modules towards the end will override commands with the same name defined previously.