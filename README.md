# 🐑 Chat Shepherd

**To work fast, we start chats with the keyboard shortcut, but those chats stay standalone and the related Projects never get their context. Chat Shepherd fixes that.**

Every day at a set time, Chat Shepherd matches each standalone chat to the right Claude Project and moves it there, so work moves faster without losing context.

## The problem
The Claude desktop quick-entry keyboard shortcut is the fastest way to start a chat. But every shortcut chat is a *standalone* chat. It never lands in a Project, so the Projects you built never get that context: the decisions, ideas and answers end up scattered across loose chats.

## What Chat Shepherd does
A Claude skill plus a daily scheduled task (5 PM by default) that:
1. Finds today's standalone chats on claude.ai
2. Reads each chat and works out which of your Projects it belongs to
3. Moves it into that Project (or only suggests a Project, in report mode)
4. Sends you a summary of which chat went to which Project

You keep the speed of the shortcut, and your Projects keep their context.

## How it works
claude.ai has no public API for moving chats, so Chat Shepherd uses **Claude in Chrome** to work in your own signed-in browser, the same way you would by hand.

## Setup
1. Install the **Claude in Chrome** extension and sign in.
2. Add `skills/chat-shepherd/SKILL.md` as a skill in Claude.
3. Create a daily scheduled task, for example: *"Every day at 5 PM, run the chat-shepherd skill in report mode and send me the summary."* Switch to `move` mode once you trust the suggestions.

## Limits
- Chrome must be open and your computer awake when the task runs.
- A chat can only be in **one** Project, so it goes to the best match.
- It never deletes, renames or sends messages in your chats.

## License
MIT
