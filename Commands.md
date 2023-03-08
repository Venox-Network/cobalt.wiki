This is the full, mostly uncategorized, list of commands that the bot has to offer (name, description, options).

- `[]` = optional
- `<>` = required

# Global

## Apps

- Echo
- Upload paste
- Dynamic react
- Translate

## Slash commands

- `/qotd`
  - `list user:[string] uses:[integer] id:[integer]`
  - `add questions:<string> delimiter:[string]`
  - `remove ids:<string>`
- `/embed json:[string]`
- `/highlight`
  - `list`
  - `add words:<string>`
  - `remove words:<string>`
- `/invite`
- `/leave server:<string>`
- `/reload`
- `/say message:<string> channel:[textchannel]`
- `/servers user:[string]`
- `/status status:[string] type:[string]`
- `/super`
  - `ban user:<string> reason:<string> duration:[string]`
  - `unban user:<string>`
  - `kick user:<string> reason:<string>`
- `/support`
- `/warn`
  - `list user:[string] id:[integer]`
  - `add user:<string> reason:<string>`
  - `remove user:[string] id:[integer]`

# Guild

## Apps

- Blacklist nickname
- Sticky message
- TTS

## Slash commands

- `/qotd`
  - `channel channel:[textchannel/newschannel]`
  - `role role:[role]`
- `/autodelete`
  - `list`
  - `enable channel:[guildchannel]`
  - `disable channel:[guildchannel]`
  - `bypass`
    - `list channel:[guildchannel]`
    - `add role:<role> channel:[guildchannel]`
    - `remove role:<role> channel:[guildchannel]`
- `/limitedmessages`
  - `list`
  - `set limit:<integer> channel:[textchannel/newschannel]`
  - `disable channel:[textchannel/newschannel]`
- `/muterole`
  - `set role:[role]`
  - `get`
- `/nickname`
  - `list`
  - `add nicknames:<string> delimiter:[string]`
  - `remove nicknames:<string> delimiter:[string]`
  - `set nickname:[string]`
  - `max max:<long (0-31)>`
  - `ban member:<member>`
  - `unban member:<member>`
  - `whitelist`
    - `list`
    - `add role:<role>`
    - `remove role:<role>`
- `/react`
  - `set channel:[textchannel] emojis:[string]`
  - `unset channel:[textchannel]`
- `/slowmode channel:[textchannel] minimum:[integer (0-21600)] maximum:[integer (0-21600)]`
- `/stats`
  - `list`
  - `add text:<string> type:<string>`
- `/statusrole`
  - `list role:[role]`
  - `add role:<role> status:<string> delimiter:[string]`
  - `remove role:<role> status:<string>`
- `/sticky message:[string]`
- `/thread`
  - `enable channel:[textchannel/newschannel] name:[string]`
  - `disable channel:[textchannel/newschannel]`
  - `ignored`
    - `list channel:[textchannel/newschannel]`
    - `add channel:[textchannel/newschannel] phrase:[string] role:[role]`
    - `remove channel:[textchannel/newschannel] phrase:[string] role:[role]`
- `/tts text:<string>`
- `/voicerole`
  - `list`
  - `add channel:<voicechannel/stagechannel> role:<role>`
  - `remove channel:<voicechannel/stagechannel> role:<role>`
- `/welcome channel:[textchannel]`