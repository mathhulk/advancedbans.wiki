Simple and sleek website panel for AdvancedBan.
- Example can be found at [here](https://mathhulk.net/ab-web-addon).

## Main Features
- Self-host
- Bootswatch themes
- Create custom themes
- Language translations
- Search punishment types
- User profile and user search
- Punishment states
- Statistical graphing
- Theme selection
- Language selection
- Live player count with IP address
- Custom support link

## Requirements
- PHP 7.0+
- MySQLi PHP extension

## Installation
Clone ab-web-addon to a local file location. Navigate to the `private.php` file, which should be located at `include\private.php`. Open the file with a text editor, such as Notepad++ for desktop or Nano for command-line. Enter the credentials for your database in the appropriate place and continue.
```php
<?php

// PRIVATE
$__private = array(
	
	// DATABASE
	"connection" => array(
	
		"host" => "host",
		"user" => "user",
		"password" => "password",
		"database" => "database",
		"table" => array(
			"punishment" => "Punishments",
			"log" => "PunishmentHistory"
			)
		),
		
	);
```

Configuration options are also available for ab-web-addon. These options allow you to change how ab-web-addon functions. The configuration file for ab-web-addon is located at `include\public.json`. Once you have made changes to the configuration file, I would suggest placing the configuration file in a JSON validator to make sure you have not removed something you should not have.
```json
{
    "default": {
		"theme": "yeti",
		"language": "en_US",
		"time_zone": "America/Los_Angeles"
	},
    "compact": false,
    "ip_ban": true,
    "messages": {
        "title": "ab-web-addon",
        "description": "Simple and sleek website panel for AdvancedBan."
    },
    "player_count": {
        "enabled": true,
        "server_ip": "mc.hypixel.net"
    },
    "support": {
        "contact": {
            "enabled": true,
            "link": "http://example.com/contact"
        },
        "appeal": {
            "enabled": true,
            "link": "http://example.com/appeal"
        }
    }
}
```

## Translations
Translating ab-web-addon is simple. Translations are located in `include\languages` and all language files follow a simple format. To translate ab-web-addon for yourself, create a new file for your language. For example, `en_US.json` is used for the English language in the United States. Then, use the following template to make your translations.
```json
{
	"name": "English",
	"author": "mathhulk",
	"terms": {
		"punishments": "Punishments",
		"support": "Support",
		"contact": "Contact",
		"appeal": "Appeal",
		"credit": "Credit",
		"themes": "Themes",
		"default": "Default",
		"languages": "Languages",
		"players": "Players",
		"search": "Search for...",
		"submit": "Submit",
		"permanently_banned": "Permanently Banned",
		"until": "Banned until ",
		"not_banned": "Not Banned",
		"inactive": "Inactive",
		"active": "Active",
		"graphs": "Graphs",
		"graph_title": "7 Days of Punishments",
		"first": "First",
		"previous": "Previous",
		"next": "Next",
		"last": "Last",
		"username": "Username",
		"reason": "Reason",
		"operator": "Operator",
		"date": "Date",
		"expires": "Expires",
		"type": "Type",
		"status": "Status",
		"ban": "Ban",
		"temp_ban": "Temp. Ban",
		"ip_ban": "IP Ban",
		"mute": "Mute",
		"temp_mute": "Temp. Mute",
		"warning": "Warning",
		"temp_warning": "Temp. Warning",
		"kick": "Kick",
		"all": "All",
		"bans": "Bans",
		"temp_bans": "Temp. Bans",
		"ip_bans": "IP Bans",
		"mutes": "Mutes",
		"temp_mutes": "Temp. Mutes",
		"warnings": "Warnings",
		"temp_warnings": "Temp. Warnings",
		"kicks": "Kicks",
		"error_no_punishments": "No punishments could be listed on this page",
		"error_not_evaluated": "N/A"
	}
}
```
Consider translating ab-web-addon into a language you are fluent in. Create a pull request and I will merge the translation into the master branch.

## Themes
Like translating ab-web-addon, theming ab-web-addon is also simple. However, ab-web-addon will always load the core files for Bootstrap and follows a Bootstrap HTML structure. Themes are stored in `include\themes` and the following is an example of how themes are stored.
```
themes /
| - cerulean
| - ...
\ - yeti /
    | - css /
        \ - bootstrap.min.css
    | - js
    \ - configuration.json
```
Static stylesheets and scripts should be placed in the appropriate `css` and `js` folders. As noted before, ab-web-addon will always load core Bootstrap files and jQuery before custom theme stylesheets and scripts.

The `configuration.json` file for your theme should follow this template.
```json
{
	"name": "Cerulean",
	"author": "Bootswatch"
}
```

## Icons
To change the icons for ab-web-addon, replace the icon files located in `assets\img` and `assets\img\icons` and the `favicon.ico` file using a tool like https://www.favicon-generator.org.

## Credit
The author of AdvancedBan is Leoko. Find AdvancedBan on [SpigotMC](https://www.spigotmc.org/resources/advancedban.8695/).
