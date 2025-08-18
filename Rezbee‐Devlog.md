# Dev Log

## August 16, 2025
- Initialized Netcord project
  - Had difficulties with reading secrets (bot token)
  - Had issues understanding Visual Studio UI (ended up switching to VSCode)

## August 17, 2025
- Attempted to refactor Netcord project to make it more modular (separate commands to its own module, refactor setup code out of main method, etc)
  - Was unable to understand Netcord documentation or C# enough to be able to refactor the code

## August 18, 2025
- Refactored the code to use discord.net instead of Netcord since it has more tutorials and more beginner friendly docs
- Refactored "Ping" slash command to its own module, and configuration loading to its own method
- Read up a little about Tasks and Await/Async
- Got stuck with Assembly and registering slash commands without dependency injection; had to use gemini ai to generate sample code that shows how to register slash commands to the discord bot
- Plan now is to become more familiar with dependency injection, event handling, etc