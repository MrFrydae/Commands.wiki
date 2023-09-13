## AutoCompletion
  - On parameters to provide Discord with autocompletion values
  - Must register completion values before they can be used

## CommandAlias
  - On the Class itself to define the base commands for all sub commands defined
  - On Subcommands to define aliases for the subcommand as root commands. Example if your command is `/foo bar` then adding a `@CommandAlias("fb")` makes `/fb` the same as `/foo bar`.

## CommandPermission
  - Placed on a sub/command to restrict access
  - Value of this command are elements of the Permission enum.

## Name
  - Must be included on **every** parameter.
  - Changes the display name of a parameter

## Description
  - Must be included on **every** parameter and command method.
  - Changes the description of a parameter or command

## Subcommand
  - Defines a subcommand on a Command class

## GlobalCommand
  - Can be added to a command
  - Allowes for commands to be sent in DMs with the bot