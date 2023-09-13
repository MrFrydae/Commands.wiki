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

# Examples

## Ping
This code creates a command `/ping` which replied with a hidden message.
Since it is a `GlobalCommand`, it can be sent in both a text channel, and a private message.
Note: Commands don't need parameters.

```Java
@CommandAlias("ping")
@Description("Pong!")
@GlobalCommand
public void onPing() {
    replyHidden(":ping_pong: Pong!").queue();
}
```

![image](https://github.com/MrFrydae/JDA-Commands/assets/38875853/38fa223a-f26e-4218-875a-31d5c690f0da)

## Mirror
This creates a command `/mirror` which duplicates a message into another channel.
This command requires the user to have the `Manage Messages` permission to execute it.

```Java
@CommandAlias("mirror")
@Description("Mirror a message into another channel")
@CommandPermission(Permission.MESSAGE_MANAGE)
public void onMirror(@Name("message") @Description("The ID of the message") String id,
                     @Name("channel") @Description("The channel you'd like to mirror to") TextChannel channel) {
    getEvent().getInteraction().deferReply(true).queue(hook -> {
        MessageChannel sentFrom = hook.getInteraction().getMessageChannel();

        sentFrom.retrieveMessageById(id)
                .onErrorFlatMap((error) -> hook.editOriginal(error.getMessage()))
                .onSuccess((message) -> {
                    String contentRaw = message.getContentRaw();

                    channel.sendMessage(contentRaw).queue();

                    hook.editOriginal("Message mirrored").queue();
                })
                .queue();
    });
}
```

![image](https://github.com/MrFrydae/JDA-Commands/assets/38875853/5801cca6-aca6-4c1b-bf90-15688e8b9dcd)

![image](https://github.com/MrFrydae/JDA-Commands/assets/38875853/a0935b40-fad2-4683-8269-def5cfccdb35)

![image](https://github.com/MrFrydae/JDA-Commands/assets/38875853/d288d060-53f3-4636-9b60-0c39316aa7bf)



