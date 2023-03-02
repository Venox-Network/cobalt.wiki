- [Global](#global)
- [Guild](#guild)

**Feature types:**
- `Command`, a feature that can be used via a slash command
- `Message app`, a feature that can be used by right-clicking on a message and going to `Apps`
- `User app`, a feature that can be used by right-clicking on a user and going to `Apps`

# Global

- [Message translate](#messsage-translate)
- [Text file paste uploader](#text-file-paste-uploader)

## Messsage translate

**Type:** Message app

The Translate app is a simple message translator that uses [LibreTranslate](https://translate.fedilab.app/). *There may be some inaccuracies while translating, as LibreTranslate is not as great as other translators, such as Google Translate.*

### Languages

The currently available languages are as follows: English, Spanish, French, German, Turkish, Russian, Dutch, Portuguese, Chinese, Japanese, Korean, Italian, Arabic, Polish, Ukrainian, Hindi, Greek, Irish, Indonesian, Czech, Swedish, Finnish, Danish, Hebrew, and Persian.

### Upcoming features

If demand is sufficient, we may look into switching to Google Translate. However, once we run out of free requests (for the month), we can have the bot automatically switch to LibreTranslate, or another translation service. This way, we wouldn't be 100% relying on Google Translate and the message translator will always work.

## Text file paste uploader

**Type:** Message app

When used, this feature will search the target message for any available **text** files for it to convert. If it doesn't find any, an error will be returned. If it finds one, it will upload the text inside the file onto https://paste.venox.network, and then reply to the message (publicly) with the paste's URL.

### Upcoming features

If demand is sufficient, we will possibly have the bot automatically upload text files (checked whenever a message is sent) onto the paste service and send the new URL.

## Custom embed builder

**Type:** Command

## QOTD

**Type:** Command

## Super moderation

**Type:** Command

## Modmail

**Type:** Command

# Guild

## Auto-message deleter

**Type:** Command

## Voice roles

**Type:** Command

## Status roles

**Type:** Command

## Auto-welcome message reactor

**Type:** Command

## Automatic thread creator

**Type:** Command

## Dynamic slowmode

**Type:** Command

## Auto-reactions

**Type:** Command, message app

## Nickname manager

**Type:** Command, user app

## Sticky messages

**Type:** Command, message app

## One-message channels

**Type:** Command

## Mute role and voice mute connection

**Type:** Command