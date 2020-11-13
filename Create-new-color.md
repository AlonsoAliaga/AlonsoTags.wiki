# How to create new colors?
To create new colors just follow the format and add it to colors.yml
```yaml
#This is the section, you don't need to copy this.
Colors:
  #This is color identifier. Make sure it's UNIQUE.
  my-custom-color:
    Enabled: true #Of course must be true
    Slot: 11 #Slot in GUI. It must be unique.
    Name: "&fMyCustomColor color"
    #Permission to use the color. Set to none to not require permission.
    Permission: "none"
    #This will be the color used. Supports color nodes.
    #If you use colors, MAKE SURE THE TAG prefix IS PLAIN TEXT WITHOUT COLOR and has {COLOR} in tag.
    #Set to "none" to use tag default color or empty if not defined.
    #HEX color is supported, format: "#RRGGBB"
    Color: "&6"
    #Message if no permission.
    No-permission-message: "&cYou don't have permission for this. Purchase &a[RANK]&c rank!"
    Items:
      Locked:
        #Supports "CUSTOM_HEAD" and any material. It also supports durability for old versions.
        #Format is "MATERIAL:DURABILITY", example: "INK_SAC:14"
        Material: "CUSTOM_HEAD"
        #Only required if Material is CUSTOM_HEAD
        Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
        #Only for 1.14+
        Custom-model-data: 0
        #If true, an enchantment will be added to the item.
        Glow: false
        Displayname: "&cMyCustomColor"
        Lore:
        - "&7MyCustomColor for your tag!"
        - ""
        - "{RIGHT-CLICK-TO-PREVIEW-MESSAGE}"
        - "&cThis should be free!"
      Unlocked:
        Material: "CUSTOM_HEAD"
        #Only required if Material is CUSTOM_HEAD
        Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
        #Only for 1.14+
        Custom-model-data: 0
        Glow: false
        Displayname: "&6MyCustomColor"
        Lore:
        - "&7MyCustomColor for your tag!"
        - ""
        - "{RIGHT-CLICK-TO-PREVIEW-MESSAGE}"
        - "&eClick to select."
```
Once you modified, save changes and run `/alonsotags reload`