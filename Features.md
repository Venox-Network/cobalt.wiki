- [Global](#global)
- [Guild](#guild)

**Feature types:**
- `Command`, a feature that can be used via a slash command
- `Message app`, a feature that can be used by right-clicking on a message and going to `Apps`
- `User app`, a feature that can be used by right-clicking on a user and going to `Apps`

# Global

- [QOTD](#qotd)
- [Custom embed builder](#custom-embed-builder)
- [Modmail](#modmail)
- [Message translate](#messsage-translate)
- [VC TTS](#vc-tts)
- [Text file paste uploader](#text-file-paste-uploader)
- [Super moderation](#super-moderation)

## QOTD

**Type:** Command

## Custom embed builder

**Type:** Command

## Modmail

**Type:** Command

## Messsage translate

**Type:** Message app

The Translate app is a simple message translator that uses [LibreTranslate](https://translate.fedilab.app/). *There may be some inaccuracies while translating, as LibreTranslate is not as great as other translators, such as Google Translate.*

### Languages

The currently available languages are as follows: English, Spanish, French, German, Turkish, Russian, Dutch, Portuguese, Chinese, Japanese, Korean, Italian, Arabic, Polish, Ukrainian, Hindi, Greek, Irish, Indonesian, Czech, Swedish, Finnish, Danish, Hebrew, and Persian.

### Upcoming features

If demand is sufficient, we may look into switching to Google Translate. However, once we run out of free requests (for the month), we can have the bot automatically switch to LibreTranslate, or another translation service. This way, we wouldn't be 100% relying on Google Translate and the message translator will always work.

## VC TTS

**Type:** Command, message app

## Text file paste uploader

**Type:** Message app

When used, this feature will search the target message for any available **text** files for it to convert. If it doesn't find any, an error will be returned. If it finds one, it will upload the text inside the file onto https://paste.venox.network, and then reply to the message (publicly) with the paste's URL.

### Upcoming features

If demand is sufficient, we will possibly have the bot automatically upload text files (checked whenever a message is sent) onto the paste service and send the new URL.

## Super moderation

**Type:** Command

# Guild

- [Automatic thread creator](#automatic-thread-creator)
- [Nickname manager](#nickname-manager)
- [Statistic channels](#statistic-channels)
- [Auto-reactions](#auto-reactions)
- [Dynamic slowmode](#dynamic-slowmode)
- [Sticky messages](#sticky-messages)
- [Status roles](#status-roles)
- [One-messaage channels](#one-message-channels)
- [Auto-message deleter](#auto-message-deleter)
- [Mute role and voice mute sync](#mute-role-and-voice-mute-sync)
- [Voice roles](#voice-roles)
- [Auto-welcome message reactor](#auto-welcome-message-reactor)

## Automatic thread creator

**Type:** Command

## Nickname manager

**Type:** Command, user app

## Statistic channels

**Type:** Command

## Auto-reactions

**Type:** Command, message app

## Dynamic slowmode

**Type:** Command

## Sticky messages

**Type:** Command, message app

## Status roles

**Type:** Command

## One-message channels

**Type:** Command

## Auto-message deleter

**Type:** Command

## Mute role and voice mute sync

**Type:** Command

## Voice roles

**Type:** Command

## Auto-welcome message reactor

**Type:** Command