<!--
  @version: v1.1.0
-->

GaGBot uses modules to dynamically enable content, to help server owners customise and extend their implementation of the bot with ease.

# Selecting Modules

The `modules` field in `config.json` can be used to specify a list of modules to load. They will be loaded from the filesystem in the order provided. This means that modules that others depend on should come first, and modules towards the end will override commands with the same name defined previously.

The `core` module will always be loaded first, and should not be included in `config.json`. Including a module twice will cause the bot to quit with an error.

# Module Structure

A module is defined by creating a directory in the `/src/modules` folder. A typical module folder should look like this:

```
name/
    commands/
        my-command.js
    events.js
```

The commands folder contains a collection of `.js` files, each of which defines a single command root to be made available when the module is loaded.

The file `events.js` includes a list of discord.js events, and the module's response to each event.

## Command Files

A command file defines a command, and the functionality to be executed when that command is used in Discord chat. A command is an extension of the class `Command`:

```js
module.exports = class PingCommand extends Command {

    constructor() {
        super(
            "ping",             // The name used to execute the command
            "Ping!",            // A description of the command
            "gagbot:core:ping", // The permissions node controlling access to execute the command
             true,              // The default permission setting
        );
    }

    execute(client, message, args) {
        message.channel.send('Pong!');
        return true;
    }
};
```

### Arguments

An optional parameter to the `Command` constructor, `args`, can be used to specify that the command requires certain arguments. `args` can take three types of data: an array, an plain object, or simply `true`. Each specifies a different format in which the `args` parameter will be passed to the `execute` function.
- `true` : Specifies that the command requires arguments, but it doesn't matter what they are. All text following the command text will be split by whitespace. 
- `[types...]` : An array of 'types'. The command expects a sequence of arguments that can be coerced into the given types. The arguments passed to `execute` can be indexed by their index in this array.
- `{"name":type, ...}` : An object of name->type pairs. The same as above, except the arguments can be indexed by name.

#### Argument Types

Currently, arguments can be one of the following types: 
- `str` : Any sequence of consecutive, non-whitespace characters, e.g `this`, `123`, `my_string`, or a string delimited by `"`, e.g. `"Hello, World!"`, `"You can \"escape\" delimiters."`
- `num` : Any sequence of characters that can be parsed as an integer or decimal number, using one of the following formats:
    - Plain number: `123`, `1.23`, `.123`, `-321`, `-0.5`, etc.
    - Scientific notation: `123e10`, `1.2E3`, `1e-23`, etc.
    - Alternative-base integer: `1011_2`, `5577ff_16`, etc.
- `bool` : Either `true`/`t` or `false`/`f` (case insensitive). Converted to a boolean `true` or `false`.
- `id` : An sequence of digit characters, e.g. `0123456878`. Used to represent the ID of an entity in Discord like a user or a message.
- `user` : Matches either an `id` or a `@tag`, which will be converted into an ID representing the tagged user.
- `role` : Matches either an `id` or a `@role`, which will be converted into an ID representing the mentioned role.
- `channel` : Matches either an `id` or a `#channel`, which will be converted into an ID representing the mentioned channel.
- `emoji` : Either a unicode emoji, or a custom discord emoji (represented in the format `<:name:id>`).

## Events

The `events.js` file includes a list of discord.js events, and the module's response to each event. Its structure is as follows:

```js
module.exports = {
    on_message(msg) {
        // Something to do on message recieved
    },
    // ...
}
```

Each function defined this object with the prefix `on_` will be fired when the corresponding event is emitted by the client. Check out [this great guide](https://github.com/AnIdiotsGuide/discordjs-bot-guide/blob/master/understanding/events-and-handlers.md) for a list of events available to the bot. Custom events, fired using `client.emit(...)`, can be handled here, too!