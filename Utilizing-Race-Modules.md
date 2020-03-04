# Utilizing Race Modules
**If you are looking for how to use the PwingRaces API, see [this wiki page](https://github.com/Pwing-Minecraft/PwingRaces-API/wiki)**.

## Installing Race Modules
Race modules are modules created for the plugin that allow you to expand it even more. While there may be plugins that hook into PwingRaces, modules are usually built to be small extensions too small to be regarded as a plugin or just something that directly enhances the plugin itself. Modules we've made will be published to our [Discord server](https://discord.gg/jn2GAjz).

Aside from that, assuming you have a module you'd like to install and utilize. The first step is dropping the module in the modules folder. Once you have done that, you can just reload PwingRaces with **/race reload** and in console, you should get a little message saying your module successfully loaded!

Modules which involve race abilities can usually be referenced by using the package name where the ability class resides. If you don't know where that belongs, it should usually be referenced in the module page, or if not, speak with the developer of it. But here is an example of how you'd define a custom ability not native to Pwing Races itself:
```yml
customability:
    ability: net.pwing.ability.CustomAbility
    ability-item: stone_sword
    required-permission: custom.ability
    cooldown: 10
    custom-option1: true
    custom-option2: 5
    # etc. etc.
```

## Creating Race Modules
_coming soon_