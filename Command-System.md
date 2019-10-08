Vixio has it's own custom command system! This system follows the same format as Skript's normal command system but is customized to work with Vixio and Discord. 

# Basic Commands 
You can create a basic command like this:
```
discord command broadcast <string>:
	trigger:
		broadcast arg-1
```
This defines the command as `test`. And takes in a string to broadcast to the server. You would use this by typing `test Hey` to broadcast 'hey' to your minecraft server. 
# Arguments 
Vixio allows you to use custom discord oriented arguments to make parsing things easier in your commands. 
They can be used as input for Vixio's syntax. So if you wanted to send a message to a textchannel you could use this:
```
discord command send <textchannel> <string>:
	trigger:
		send arg-2 to arg-1 with event-bot
``` 
and use it as `send #proficient-testing Hi!` to send `Hi!` to the channel named proficient testing in the current guild. 
## Take into account that if multiple items are inputted into a vixio command they will be ignored. This is the same for if you input say a name and there are multiple channels with the same name, vixio will not let you use something as an argument unless it is unique to the item. I.e you can not user a users name for <user> because there can be multiple users with that name. 
# Possible Arguments
1. Member
2. User
3. Channel 
4. TextChannel
5. VoiceChannel
# Entries 
Vixio has a decent list of entires to make your command exactly how you want it. 
You use a entry just like the normal command system, like this:
```
# Command to get ping
discord command ping:
	description: Get my current ping
	prefixes: {@prefix}, "%mention tag of event-bot% "
	bots: {@bot}
	usage: ping
	trigger:
		set {_now} to system millis
		send "Ping" to event-channel with event-bot and store it in {_ping}
		edit {_ping} to show "Pong! %difference between {_now} and system millis%ms!"
```
This would mean you can use either the bots mention tag or a option set to a string as the prefix for a command. This also means that only the bot named {@bot} will react to this command. 
* Descriptive entries like `description`, `usage`, and `aliases` can be used to create an automatic building help command. Because each of these values can be accesses using say, `description of vixio command "ping"` which would give you `Get my current ping`. 
# Possible Entires
1. Aliases # Can take multiple strings like so: `aliases: info, user`
2. Roles # Takes the names of roles that can use the command 
3. Description # A brief description of the command. Can just be written out normally without quotes like so: `description: another vixio command`
4. Usage # Resembles how to use the command. Can be written out without quotes like so: `usage: cmd <member>`
5. Bots # This takes the names of vixio bots that are able to use the command like so: `bots: Jewel`. The event will only fire for those bots 
6. Executable In # This can take `guild` or `dm`. If `guild` then the command only works in a Guild and the same logic for `dm`. Some things can only be ran with a guild provided, say the play effect so you can only have those commands executable in a `guild`. 
# Including a bot 
You will notice most Vixio syntax require a bot to run the action with, this is to insure the bot you want is running the provided action. In Vixio commands and events, Vixio has a system that will assume the bot so you don't need to type `event-bot` on every line in your command when the event/command already has a bot. This is how most people who report multiple sending messages have their problem, they do not provide a `bots` entry and have two bots logged in therefore both bots see the command and both bots send the message. 
