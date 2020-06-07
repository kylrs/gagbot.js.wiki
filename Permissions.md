## Introduction

GaGBot uses permissions to restrict access to the bot's functionality. Commands each have a permission **node**. If that node is allowed for a user, they are can execute the command. Commands also have a default permission setting, which is used if a user hasn't been either allowed or denied the command's node. The server owner can execute all commands, regardless of any other permissions they've been granted.

## Nodes explained

A **node** is a string of lower-case words, separated by colons (`:`). For example, the node required to execute the `!ping` command is `gagbot:core:ping`. Nodes belonging to official gagbot.js modules will always look like this: `gagbot:modulename:foo`, but anything following the format is valid.

**Valid**:
- `my:custom:node`
- `thisnodeisasingleword`
- `a:deeply:nested:node:is:fine:too`

**Invalid**:
- `Upper:CASE:is:BAD`
- `too::many:colons`
- `trailing:colon:`
- `:leading:colon`
- `numb3r5:&:$ymb()ls:=:bad`

## Granting permissions

### `!permset`
Using the `permset` command, a permissions node can be either allowed or denied to all users who have a certain role. Writing `!permset @NoPing gagbot:core:ping false` will prevent all users with the `@NoPing` role using `!ping`.

### The `*` Wildcart
When a node is granted using `permset`, it can optionally end in `:*`. This `*` character is a wildcard, meaning any permissions below the previous node in the tree can be used. For example, allowing `gagbot:*` would allow users access to all commands added by GaGBot. 

The more specific a node is, the higher priority it has. Even if `gagbot:*` is true, `gagbot:core:*` or `gagbot:core:ping` being `false` would prevent the user from using `!ping`. 

### Calculating permissions 
When calculating who can use a command, GaGBot will iterate over a user's roles, starting at the **highest** ranked role. The first role encountered that has *explicitly* been allowed or denied the relevant permission node will be used to choose whether or not to allow the command to be executed. If no roles are found that possess the node, the command's default will be used.

