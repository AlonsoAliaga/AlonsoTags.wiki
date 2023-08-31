# Convert old tags to dyeable tag
This is only useful if you are using **premium version**. Get the premium version **[here](https://www.spigotmc.org/resources/83664/)**!

⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Only premium version support these options.**\
 &nbsp;&nbsp;&nbsp;&nbsp;**Do not attempt to use these options in free version, you might break something.** \
⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

To convert tags from free version to premium version, which support dyeable tags you must do the following.

There are some options you need to look for and edit them or add them if they are not there.
Options you must edit are the following:

```yaml
Tags: #This is the tags section
  your-tag: #This is your tag identifier, remember this needs to be lowercase and can contain only numbers, letters and dash ( - )
    Dyeable: true #You must add this option and set it to true if it's not.
    Default-color: "&6" #You need to select a default color for the tag. This is the color for everyone that doesn't have access to other colors.
    Tag: "{COLOR}[NEW]" #You already have this, but you need to replace your old color with {COLOR} placeholder. This will be replaced later with selected color/dye.
    #This is completely optional. You can add some placeholders to your lores.
    #These will be replaced/ignored depending on tags options. Tag loading process is smart,
    #Even if you have {DYEABLE} placeholder, if tag is not dyeable, that line will be ignored and won't be displayed.
    #Same with {RIGHT-CLICK-TO-PREVIEW-MESSAGE} placeholder. If preview is not enabled line will not be displayed.
    Lore:
      Locked:
      - "&7YourTag for veterans."
      - "&7Preview: &f{TAG}"
      - "{DYEABLE}"
      - ""
      - "{RIGHT-CLICK-TO-PREVIEW-MESSAGE}"
      - "&cUnlock automatically."
      Unlocked:
      - "&7YourTag for veterans."
      - "&7Preview: &f[NEW]"
      - "{DYEABLE}"
      - ""
      - "{RIGHT-CLICK-TO-PREVIEW-MESSAGE}"
      - "&eClick to select."
      Selected:
      - "&7YourTag for veterans."
      - "&7Preview: &f[NEW]"
      - "{DYEABLE}"
      - ""
      - "&aSelected."
    #You can leave the other options as they are.
```

Once you finished editing tags run `/alonsotags reload` and tags should be ready to be dyed and used!

⚠️ Reminder: This only works in **[AlonsoTags Pro](https://www.spigotmc.org/resources/83664/)** (AlonsoTags premium version). If you enjoyed AlonsoTags consider supporting me by purchasing this premium version.