Below is a more detailed version of the documentation included in the Ultra-VIP main config file `addons/sourcemod/configs/ultra_vip_main.cfg`.  

The config file has 2 main sections:  
| Section | Description |
| --- | --- |
| Global configuration | Settings for the whole plugin. These affect every service. |
| Services | A list of each service that can be given to players and its settings.| 


# What is a "service"?
A "service" is what Ultra-VIP calls a group of settings that can be applied to a player.  
Think of them as groups of bonuses (similar to how discord roles are groups of different permissions, if that is clearer).  

A service is automatically given to a player if they have the required admin permissions.  
The plugin supports an unlimited number of services, but players can only have access to 1 at a time.  

Services can be assigned to players using any of the following:  
 1. Admin Flags (Legacy permission system)
 2. Admin Overrides (Group permission system)
 3. Manually assigning to a Steam ID.

Pick any combination of these you prefer to use for your server.

If a player has access to more than one service, they will only get whichever service has
the higher "priority" setting.


# Adding a service
In the config file you will see a section like:
```keyvalues
"Services"
{
   // list of services in here
}
```

Add a new service by copying this [example service template](https://github.com/Mesharsky/Ultra-VIP/wiki/Example-Service-Template) **OR** this [minimal service template](https://github.com/Mesharsky/Ultra-VIP/wiki/Minimal-Service-Template) (same thing but without comments) into
where it says `// list of services in here`.

Make sure to add it onto the end of the list if you already have other services there, like this
```keyvalues
"Services"
{
    ////////////////////////////////
    // VIP
    ////////////////////////////////

    "VIP"
    {
        // VIP Settings
    }

    ////////////////////////////////
    // END OF VIP SETTINGS
    ////////////////////////////////

    ////////////////////////////////
    // Super-VIP
    ////////////////////////////////

    "Super-VIP"
    {
        // Super-VIP Settings
    }

    ////////////////////////////////
    // END OF Super-VIP SETTINGS
    ////////////////////////////////
}
```

*The large comments with `////` are to make scrolling through the file easier. They're completely optional.*

Be sure to configure the name of the service as well as the chat tags in the `Main Configuration`!


# Configuring a Service
WIP


# Inheriting Services
To make it easier to create multiple services, a service can "inherit" (copy) all of the settings
from another service. Allowing you to only change the values that are different between them.

The only settings that are always required are:
    - "service_enabled"
    - "flag"            (if original service has it set)
    - "override"        (if original service has it set)

To inherit a service, simply add the following into the "Main Configuration" section:

    "inherit_from_service"      "Name of original service"

Example:

    "Admin"
    {
        "Main Configuration"
        {
            "inherit_from_service"  "VIP"
            "service_enabled"       "1"

            "flag"                  "b"

            "scoreboard_tag"        "[Admin]"
        }
    }


# Round Numbers
Features can be enabled by a specific round.
The number always refers to the rounds since the start of the half, with `"1"` being the pistol round.

Round numbers can also use the following special values:

| Special Value | Description |
| --- | --- |
| `"WARMUP ONLY"` | Enable only during warmup. |
| `"MATCH POINT"` | Enable when the game is at match point. |
| `"PISTOL ROUND"` | Enable only during the first round of each half. |
| `"LAST OF HALF"` | Enable only during the last round of a half. |


# Root Admin
Root admins will not get any service unless the `root_service` setting is set (in the `Global Configuration` section).


# Chat Colors
Some features will say they support chat colors.
This is the list of colours that are supported:

| Color Codes | | | |
| --- | --- | --- | --- |
| `{default}` | `{darkred}` | `{green}` | `{lightgreen}` |
| `{red}` | `{blue}` | `{olive}` | `{lime}` |
| `{lightred}` | `{purple}` | `{grey}` | `{yellow}` |
| `{orange}` | `{bluegrey}` | `{lightblue}` | `{darkblue}` |
| `{grey2}` | `{orchid}` | `{lightred2}` | |