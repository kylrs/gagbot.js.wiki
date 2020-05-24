## Introduction

The following is a list of official modules implemented by GaGBot, along with commands and other functionality included in those modules.

## `core`

The `core` module is always enabled. It handles basic functionality like handling commands, bot startup, and permissions.

### Commands

| Name | Arguments | Description | Permission Node | Default |
| ---- | --------- | ----------- | --------------- | ------- |
| ping | | Reply with "Pong!" | `gagbot:core:ping` | true |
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

## `greet`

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
| `{{discriminator}}` | The number after someone's username | 2154 |

### Other Functionality
- Automatically greets new users