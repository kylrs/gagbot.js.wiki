## Introduction

The following is a list of official modules implemented by GaGBot, along with commands and other functionality included in those modules.

## `core`
Added in `r20.1.0`.

The `core` module is always enabled. It handles basic functionality like handling commands, bot startup, and permissions.

### Commands

| Name | Arguments | Description | Permission Node | Default |
| ---- | --------- | ----------- | --------------- | ------- |
| ping | | Reply with "Pong!" | `gagbot:core:ping` | true |
| prefix | `[str:prefix]` | Show the prefix used to summon the bot in this guild. If a new prefix is specified, change the prefix for this guild. | `gagbot:core:prefix` | false |
| permset | `role` `str:node` `bool:allow` | Set a permission node for a role. | `gagbot:permission:set` | false |
| permunset | `role` `str:node` | Revoke a permission node for a role. | `gagbot:permission:set` | false |
| permclear | `role` | Revoke all permission nodes for a role. | `gagbot:permission:set` | false |
| permlist | `role` | List all permissions defined for a role. | `gagbot:permission:list` | false |
| permcheck | `role` `str:node` | List all permissions defined for a role, below a certain node. | `gagbot:permission:list` | false |

### Other Functionality
- Command handling
- Event handling
- Bot loading
- Permissions


## `admin`
Added in `r20.2.0`.

`admin` contains, well, admin commands - that is, features that might come in handy with the day-to-day running of a server.

### Commands

| Name | Arguments | Description | Permission Node | Default |
| ---- | --------- | ----------- | --------------- | ------- |
| purge | `[channel]` (`<count:num>` \| `since <message>`) [`from <user>`] | Purge either the last `count` messages, or all messages since `message`. A maximum of 100 messages may be deleted at once. If a user is specified using `from <user>`, only messages from that user will be deleted. If a `channel` is specified, messages will be deleted from that channel, otherwise, the command effects the current channel. The bot will send a message to say it's deleting messages. Whilst that message exists, the bot is still deleting - it may take some time. | `gagbot:admin:purge` | false |


## `logging`
Added in `r20.2.0`.

This module allows server admins to keep track of certain events that take place in the server, by having them logged to configured channels.

### Commands
| Name | Arguments | Description | Permission Node | Default |
| ---- | --------- | ----------- | --------------- | ------- |
| log set | `channel` `types...` | Set which `types` of event to log in the specified `channel`. This overwrites event types previously assigned to this channel. | `gagbot:logging:channel` | false |
| log check | `channel` | Check which types of event are logged in the specified `channel`. | `gagbot:logging:channel` | false |
| log list |  | Display a list of all log channels, and which events they track. | `gagbot:logging:channel` | false |
| log delete | `channel` | Stop logging events in the specified `channel`. | `gagbot:logging:channel` | false |

\* The `types` argument should be a list of one or more event types, separated by whitespace, e.g. `!log set #logging member message`. The available event types are as follows:

- `member`
    - When a new user joins the server
    - When a user leaves the server
- `message`
    - When a user edits their message
    - When a message is deleted
- `voice`
    - When a user joins a voice channel
    - When a user leaves a voice channel
    - When a user moves from one voice channel to another

## `greet`
Added in `r20.2.0`.

The `greet` module is designed to facilitate a "waiting room" channel, where new users will be greeted by the bot, and can then be added as members to the server by staff.

### Commands

| Name | Arguments | Description | Permission Node | Default |
| ---- | --------- | ----------- | --------------- | ------- |
| greet | `user` | Send a greeting message to the user. | `gagbot:greet:send` | false |
| greetmessage | `str:message` | Set the greeting message to use to greet users. Details below. | `gagbot:greet:set` | false |
| greetchannel | `channel` | Set the channel in which to automatically greet new users. | `gagbot:greet:set` | false |
| greetdelete | | Stop greeting users, and reset greeting-related config. | `gagbot:greet:delete` | false |
| greetrole | `role` | Set the role to add to members when `!am` is used. | `gagbot:greet:set` | false |
| am | `user` | Add the role set by `!greetrole` to the tagged user. | `gagbot:greet:addmember` | false |

When you use `!greetmessage` to set the greeting message, the `message` string can contain any of the following "tags", which will be replaced by a value related to the user being greeted.

| Tag | Replacement | Example |
| --- | ----------- | ------- |
| `{{tag}}` | Mention the user. | @Kay |
| `{{username}}` | The user's username. | kylrs |
| `{{discriminator}}` | The number after their username. | 2154 |

### Other Functionality
- Automatically greets new users

## `reactionroles`
Added in `r20.2.0`.

Reaction Roles allow users to assign themselves roles by reacting to messages. Admins can create rolesets - mappings of emojis to roles - that can be bound to messages, turning them into react menus.

### Commands

| Name | Arguments | Description | Permission Node | Default |
| ---- | --------- | ----------- | --------------- | ------- |
| rrset add | `str:roleset` `emoji` `role` | Add a react/role pair to the named set. If the set doesn't exist, create it. | `gagbot:reactionroles:set` | false |
| rrset update | `str:roleset` `emoji` `role` | Update the role granted by an existing emoji in the roleset. | `gagbot:reactionroles:set` | false |
| rrset remove | `str:roleset` `emoji` | Remove the react/role pair for the given emoji. | `gagbot:reactionroles:set` | false |
| rrset clear | `str:roleset` | Remove all entries from the roleset. | `gagbot:reactionroles:set` | false |
| rrset list | `str:roleset` | List all entries in the roleset. | `gagbot:reactionroles:set` | false |
| rrset togglex | `str:roleset` | Toggle whether multiple roles can be selected from the same menu. Initially `false`. | `gagbot:reactionroles:set` | false |
| rrbind | `str:roleset` `channel` `id:message` | Add all roles from the roleset, and start granting roles when users use the reacts. | `gagbot:reactionroles:bind` | false |
| rrunbind | `str:roleset` | No longer grant roles when users use the reacts. | `gagbot:reactionroles:bind` | false |
| rrupdate | `str:roleset` | Make sure all the roles from the roleset are present on the bound message, and ensure that no extra reactions are present. | `gagbot:reactionroles:bind` | false |

Where a command takes an `emoji`, you can also supply a string of the format `$abc_def` where `abc_def` is the name of a custom emoji provided by GaGBOT. A list of these emojis can be found [here](https://github.com/kylrs/gagbot.js/wiki/Custom-Emojis).

### Other Functionality
- Assign roles to users when they react to reaction role menu messages.