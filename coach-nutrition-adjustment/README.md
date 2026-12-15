# Nutrition adjustment

Diagnose why a trainee is not progressing on their nutrition plan before touching calories (not logging, not following the menu, weigh-in noise, activity drop, truly stalled), then propose a change that follows the coach's own rules and apply it after approval. Also runs a weekly scan of all trainees.

This plugin is for fitness coaches and dietitians who run their business on [Coach Platform](https://www.coach-platform.com/en). It adds one skill that teaches Claude to carry out this workflow the way the coach works, using the coach's own trainees, plans, menus and messages.

## Try it

After installing, open a new chat and ask, for example:

> Why isn't Dana losing weight?

The skill works in Hebrew and in English.

## What it connects to

The plugin declares one remote MCP connector, `coach-platform`, at `https://api.coach-platform.com/api/public/mcp`. Claude asks you to sign in to your Coach Platform account the first time the connector is used. The connector needs a Coach Platform account with the AI assistant add-on.

## Data handling

- The skill reads data from your own Coach Platform account through the connector: trainees, check-ins, training plans, nutrition menus, meetings and chats.
- It sends data only to the Coach Platform connector above. It does not call any other service, run local commands or store data outside your Coach Platform account.
- Any change, such as sending a message to a trainee or updating a plan, happens only after you approve it in the chat.

## Support

support@coach-platform.com
