This page is dedicated to various different useful macros people have asked for or contributed.

## System Generated Macros
The system generates certain macros with drag and drop functionality.

### Dragging Items from Actors
These macros can be used if the actor is selected. Note the only item types this supports currently are weapons, skills, prayers, spells, and traits. 
![2020-01-31_19-43-10](https://user-images.githubusercontent.com/28637157/73584956-f586f380-4461-11ea-9a2c-d6c6811e0b59.gif)

### Dragging Actors and Journal Entries
These macros open the entity's sheet.
![2020-01-31_19-45-57](https://user-images.githubusercontent.com/28637157/73585007-69290080-4462-11ea-8767-375baa26207b.gif)

## Script Macros
These macros are custom scripts to provide useful functionality.

***

### Test a Skill
Since skills are not draggable, you can still easily make a macro to do so.

```WFRP_Utility.rollItemMacro("Athletics");```

***

### Roll Winds and Weather Tables

```
ChatMessage.create({content : WFRP_Tables.formatChatRoll("winds"), user : game.user.id})
ChatMessage.create({content : WFRP_Tables.formatChatRoll("weather"), user : game.user.id})
```
**Note**: Weather table requires [Enemy in Shadows Module](https://github.com/moo-man/EiS-FVTT)