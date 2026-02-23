## What are custom fields? 🤯
Custom fields is a new feature introduced in 2.3.1-BETA-PRO for the [Premium version](https://alonsoaliaga.com/AlonsoTagsPro) of AlonsoTags.

> [!IMPORTANT]
> Premium version is **required** to use custom fields feature.\
> **You can purchase [💎 Premium version here](https://alonsoaliaga.com/AlonsoTagsPro).**

## What are they for? 🤔
These fields allows server owner to choose and extra data to display when a user selects a specific tag.\
**Custom fields available by default:** `prefix`, `suffix` and `extra`.

> [!NOTE]
> Default fields are available when plugin is installed.

## How to register/add/remove custom fields? ✏️
In `AlonsoTags/config.yml`, modify the list in `Options.Premium.Custom-fields` path.\
You can add as many as you want or remove the ones you don't use.\
**They must be lower case and can only contain letters, numbers and dashes.**

**Examples of allowed fields:**\
`prefix` ✅\
`suffix` ✅\
`left-icon` ✅\
`right-icon` ✅\
**Examples of NOT allowed fields:**\
`-icon` ❌ _(Cannot start with dash)_\
`icon-` ❌ _(Cannot end with dash)_\
`tag_icon` ❌ _(Cannot contain other than letters, numbers or dashes)_\
`120` ❌ _(Cannot contain only numbers)_\

> [!WARNING]
> To be able to use a specific custom field, it must be registered in config.yml file.\
> After modifying, run `/alonsotags reload` to load them.

## How to start using custom fields? ✏️
This is an example of how a tag configuration currently looks like.
```yaml
Tags:
  love-tag:
    Material: NAME_TAG
    Custom-model-data: 0
    Item-model: "none" #Requires "namespace:key"
    Dyeable: true
    Default-color: "&c"
    Hide-flags: true
    Tag: "{COLOR}[LOVE]"
    Displayname: "&7&l{COLOR}Love Tag"
    Recognition-title: "&f{COLOR}❤ I'm in love ❤"
    Permission: "none"
    Price: 0
    Cost:
      #Type? Available types: LEVEL,VAULT,TOKEN_MANAGER,PLAYER_POINTS,MATERIAL
      Type: "VAULT"
      #Material if type is MATERIAL?
      Material: "DIAMOND"
    Unbreakable: false
    Description:
    - "&7Tag for people in love."
    Lore:
      Locked:
      - "&7Tag for people in love."
      - "&7Preview: &f{TAG}"
      - "&7Recognition title:"
      - "&f{RECOGNITION-TITLE}"
      - "{DYEABLE}"
      - ""
      - "{RIGHT-CLICK-TO-PREVIEW-MESSAGE}"
      - "&cUnlocks automatically."
      Unlocked:
      - "&7Tag for people in love."
      - "&7Preview: &f{TAG}"
      - "&7Recognition title:"
      - "&f{RECOGNITION-TITLE}"
      - "{DYEABLE}"
      - " "
      - "{RIGHT-CLICK-TO-PREVIEW-MESSAGE}"
      - "&eClick to select."
      Selected:
      - "&7Tag for people in love."
      - "&7Preview: &f{TAG}"
      - "&7Recognition title:"
      - "&f{RECOGNITION-TITLE}"
      - "{DYEABLE}"
      - " "
      - "&aSelected."
    No-permission-message: "&cYou don't have permission to use this tag!"
    Not-enough-money-message: "&cYou don't have enough money to purchase this tag!"
    Purchase-commands: []
    Select-commands:
      Pre: []
      Post: []
```

To use custom fields, we need to add an additional section.\
For this example we will use the field `prefix` (already registered in `config.yml` file)

```yaml
    #This section is under development and will might not work correctly.
    #Use it under your own risk. Report issues on https://alonsoaliaga.com/discord
    Custom-fields:
      prefix: #This is the identifier registered in config.yml file
        Value: "[❤️]" #Value to be displayed when using this field
        Parse: false #Should plugin parse this text using PlaceholderAPI?
        Formats: #These are the formats available: Chat, Tab and Score.
          Chat: "{VALUE}"
          Tab: "{VALUE} "
          Score: "{VALUE}"
```
The formats are an easy way to use a specific spacing for each display site.

## Using these custom fields ⚔️
123
