This page is dedicated to various different useful macros people have asked for or contributed.

## Roll Winds and Weather Tables

```
ChatMessage.create({content : WFRP_Tables.formatChatRoll("winds"), user : game.user.id})
ChatMessage.create({content : WFRP_Tables.formatChatRoll("weather"), user : game.user.id})
```
**Note**: Weather table requires [Enemy in Shadows Module](https://github.com/moo-man/EiS-FVTT)