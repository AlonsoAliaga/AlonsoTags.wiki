## General placeholders 👤
Available placeholders for PlaceholdersAPI.
### %alonsotags_developer%
Returns plugin developer.\
**Example:** AlonsoAliaga
### %alonsotags_version%
Returns plugin version.\
**Example:** 0.1-BETA
## Tags placeholders 🔖
### %alonsotags_tag_of_IDENTIFIER% (🔰 PREMIUM ONLY - Added in 2.1-BETA-PRO)
Returns the tag from the specified tag IDENTIFIER.\
**Example:** "%alonsotags_tag_of_rekt-tag%" => "[REKT]"
### %alonsotags_recognition_title_of_IDENTIFIER% (🔰 PREMIUM ONLY - Added in 2.1-BETA-PRO)
Returns the recognition title from the specified tag IDENTIFIER.\
**Example:** "%alonsotags_recognition_title_of_rekt-tag%" => "💀 Serial Killer 💀"
### %alonsotags_total_tags% (🔰 Added in 2.3-BETA[-PRO])
Returns the current amount of tags in the server.\
**Example:** "250"
### %alonsotags_unlocked_tags% (🔰 Added in 2.3-BETA[-PRO])
Returns the current amount of unlocked tags by the player.\
**Example:** "130"
### %alonsotags_total_tags% (🔰 Added in 2.3-BETA[-PRO])
Returns the current amount of locked tags the player has.\
**Example:** "120"
### %alonsotags_tag%
Returns current player tag. (Do not use)\
**Example:** "[REKT]"
### %alonsotags_tag_chat%
Returns current player tag with chat format specified in config.yml\
**Example:** "[REKT] "
### %alonsotags_tag_tab%
Returns current player tag with tab format specified in config.yml\
**Example:** " [REKT]"
### %alonsotags_tag_identifier%
Returns current player tag identifier with identifier format specified in config.yml\
**Example:** rekt-tag
### %alonsotags_tag_scoreboard%
Returns current player tag with scoreboard format specified in config.yml\
**Example:** "[REKT]"
### %alonsotags_tag_description% (🔰 Added in 2.1.3-BETA[-PRO])
Returns current player tag description from tags.yml in "Description" section.\
**Example:** "§7This is a tag description!"
### %alonsotags_recognition_title% (🔰 PREMIUM ONLY - Added in 2.1-BETA-PRO)
Returns current player recognition title with default format specified in config.yml\
**Example:** "💀 Monster Hunter 💀"
### %alonsotags_recognition_title_chat% (🔰 PREMIUM ONLY - Added in 2.1-BETA-PRO)
Returns current player recognition title with chat format specified in config.yml\
**Example:** "💀 Monster Hunter 💀" or "No title"
### %alonsotags_recognition_title_name_tag% (🔰 PREMIUM ONLY - Added in 2.1-BETA-PRO)
Returns current player recognition title with name tag format specified in config.yml\
**Example:** "💀 Monster Hunter 💀" or empty line (by default)
### %alonsotags_recognition_title_scoreboard % (🔰 PREMIUM ONLY - Added in 2.1-BETA-PRO)
Returns current player recognition title with scoreboard format specified in config.yml\
**Example:** "💀 Monster Hunter 💀" or "No title"
### %alonsotags_has_unlocked_tag-identifier% (🔰 Added in 2.2.1-BETA[-PRO])
Returns if player has a tag unlocked. (Permission or purchased)\
**Example:** %alonsotags_has_unlocked_rekt-tag% can return `true` or `false`
### %alonsotags_is_purchasable_tag-identifier% (🔰 Added in 2.3.0-BETA[-PRO])
Returns if a tag is a purchasable tag. (Requires money to be obtained)\
**Example:** %alonsotags_is_purchasable_rekt-tag% can return `true` or `false`
### %alonsotags_total_tags% (🔰 Added in 2.3.1-BETA[-PRO])
Returns the amount of available tags in the server.\
**Example:** %alonsotags_total_tags% returns `27`
### %alonsotags_unlocked_tags% (🔰 Added in 2.3.1-BETA[-PRO])
Returns the amount of unlocked tags by the player.\
**Example:** %alonsotags_unlocked_tags% returns `5`
### %alonsotags_locked_tags% (🔰 Added in 2.3.1-BETA[-PRO])
Returns the amount of locked tags for the player.\
**Example:** %alonsotags_locked_tags% returns `22`
### %alonsotags_restoreall_PLACEHOLDER WITHOUT PERCENTAGE% (🔰 Added in 2.1-BETA)
+ Returns the original string before colors were parsed. HEX colors are included.\
**Example:** %alonsotags_restoreall_vault_prefix% returns `§x§a§b§c§d§e§f§lModerator` then it will convert it to `&#abcdef&lModerator`\
⚠️ This is extremely useful if a placeholder you have make weird things with colors.
### %alonsotags_legacyrestoreall_PLACEHOLDER WITHOUT PERCENTAGE% (🔰 Added in 2.1-BETA)
+ Returns the original string before colors were parsed (Weird legacy format). HEX colors are included.\
**Example:** %alonsotags_legacyrestoreall_vault_prefix% returns `&x&a&b&c&d&e&fModerator` then it will convert it to `&#abcdefModerator`\
⚠️ This is extremely useful if a placeholder you have make weird things with colors.
### %alonsotags_addampersandhex_PLACEHOLDER WITHOUT PERCENTAGE% (🔰 Added in 2.1-BETA)
+ Fixes placeholders that return hex colors in #rrggbb format.\
**Example:** %alonsotags_addampersandhex_vault_prefix% returns `#abcdefModerator` then it will convert it to `&#abcdefModerator`\
⚠️ This is extremely useful if a placeholder you have make weird things with colors.
### %alonsotags_removeampersandhex_PLACEHOLDER WITHOUT PERCENTAGE% (🔰 Added in 2.1-BETA)
+ Modifies placeholders output that return hex colors in &#rrggbb format if you need it.\
**Example:** %alonsotags_removeampersandhex_vault_prefix% returns `&#abcdefModerator` then it will convert it to `#abcdefModerator`\
⚠️ This is extremely useful if a placeholder you have make weird things with colors.
### %alonsotags_colorize_PLACEHOLDER WITHOUT PERCENTAGE% (🔰 Added in 2.3.1-BETA)
+ Parses the placeholder and parses the colors.\
**Example:** %aalonsotags_colorize_vault_prefix% returns `&#abcdef&lModerator` then it will convert it to `§x§a§b§c§d§e§f§lModerator`\
⚠️ This is extremely useful if a placeholder you have doesn't parse colors.
## Custom fields placeholders 🤯 (🔰 PREMIUM ONLY - Added in 2.3.1-BETA-PRO)
Introduced in 2.3.1-BETA-PRO, AlonsoTagsPro allows the server owners the possibility to add\
additional fields to be displayed when a player selects specific tags.

These fields are selected by the owner at the moment of editing/creating tags.

> [!IMPORTANT]
> You must modify the custom fields available before using them.\
> 🖱️ [**Click here for more information about how to create them.**](https://github.com/AlonsoAliaga/AlonsoTags/wiki/About-custom-fields)

For this examples. We will use the field `prefix`.

### %alonsotags_custom_field_chat_field-identifier%
Returns the custom field associated to the provided field identifier for the selected tag of the player with the chat format.\
If none selected or empty, returns an empty string.\
**Example:** %alonsotags_custom_field_chat_prefix% returns `[H]` or ` ` (empty)

### %alonsotags_custom_field_tab_field-identifier%
Returns the custom field associated to the provided field identifier for the selected tag of the player with the tab format.\
If none selected or empty, returns an empty string.\
**Example:** %alonsotags_custom_field_tab_prefix% returns `[Hero]` or ` ` (empty)

### %alonsotags_custom_field_score_field-identifier%
Returns the custom field associated to the provided field identifier for the selected tag of the player with the score format.\
If none selected or empty, returns an empty string.\
**Example:** %alonsotags_custom_field_score_prefix% returns `[Hero]` or ` ` (empty)