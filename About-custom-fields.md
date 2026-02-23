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
> To be able to use a specific custom field, it must be registered in config.yml file.



