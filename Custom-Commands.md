# How to Create Custom Commands

## Creating the File
- Start by creating a new file in the /plugins/Nhplugin/scripts/commands directory. For this example the command file will be called fly.js

## Creating the Function
- All commands created using the default configuration require the following function format:
```javascript
function <command_name>(sender, commandName, args, nhplugin, event)
```
- The sender is the instance of the CommmandSender
- The commandName is the name of the command that was invoked
- The args are the arguments that were provided on command invocation
- The event is the event that was called when the command was invoked (Provided for more granular control over command implementations) 

## Writing the Command
- To write the command many of the default objects from both the Bukkit and Spigot APIs are loaded by default (For a full list see [here](https://github.com/BDXGaming/Nhplugin/wiki/Built-in-Javascript-Objects-(Accessible-Java-Classes)))
- Below is an example of the fly command to put in the fly.js file
```javascript
function fly(sender, commandName, args, nhplugin, event){
     if(sender.hasPermission("nh.fly")){
          sender.setAllowFlight(true); // The player is now flying
     }else{
          sender.sendMessage(permissionErrorMessage); // Sends the default lacking permissions to execute message
     }
}
```

## Registering the Command
- To register the command use the command.js file located in /plugins/Nhplugin/scripts
- Add the following line to the top of the file
```javascript
load(fileLocationBase+"commands/fly.js")
```
- Next add the command name and the function to the commandFunctions object. It will follow the format below (command name: function name):
```javascript
var commandFunctions = {"fly":fly}
```
- Lastly in the config.yml file the command can be added to support tab completion (see below):
```yml
commandNames:
  - fly
```

Congrats! You have created your first command using Nhplugin! However, this is only a sample of what can be done. Full command argument tab completion and many other customizations can still be done!