# Bot.TwilioWhatsappIntegration

Connects WhatsApp (through Twilio) to a bot built on the Microsoft Bot Framework, using the Direct Line API.

Twilio posts each incoming WhatsApp message to the web app's `api/BotApi` endpoint. The app sends it to the bot over Direct Line, waits for the bot's replies and returns them to Twilio as a TwiML response. A shared location (latitude and longitude) is passed to the bot as JSON.

## Projects

| Project | Purpose |
|---|---|
| `WhatsppDirectLineInterface` | ASP.NET Core web app with the Twilio webhook endpoint |
| `Lib.DirectlineAPI` | Wrapper around the Bot Framework Direct Line client |
| `Lib.Logging` | Small logging helper |

## Status

Older code that targets .NET Core 3.1, which is out of support. You need your own Twilio account with WhatsApp enabled and a Bot Framework bot with a Direct Line secret. Nothing in this repository contains credentials.
