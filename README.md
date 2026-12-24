<h1 align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/before-the-fall-centred-dark.svg"><img src="assets/before-the-fall-centred-light.svg" alt="Before the Fall. Restoring FINAL FANTASY XIV 1.0 (v1.23b)"></picture>
</h1>

I'm working to bring back **FINAL FANTASY XIV** as it was in 1.0 (v1.23b): the 2010 release, before *A Realm Reborn* replaced it.

Most of my time goes into Seventh Umbral, a currently private fork of [Project Meteor](https://bitbucket.org/Ioncannon/project-meteor-server). I fix what's broken, wire up quests and combat, and work out the rest from the client itself. The intention is to have all three major starting zones working, including their fundamental dungeons and the overall open world. NPCs and their dialogue come first, the lore of 1.0 is much more important to me, personally, than any of the other functions.

### Projects
- **seventh-umbral**: the server (C#, Lua, MySQL).
- **[seventh-umbral-manager](https://github.com/forty4ngels/seventh-umbral-manager)**: a control panel for starting, stopping and watching the servers.
- **[calamity-launcher](https://github.com/forty4ngels/calamity-launcher)**: maintained client for connecting to 1.0 servers.

### How it's built
This project is **AI-assisted**. I use Claude to speed up development and to track down bugs I couldn't have found with my own skillset: things like client crashes, packet timing and decades-old engine quirks. I decide what gets built and test every change in game.

Morally, I hold no reservations in the deployment of AI-assisted code, or using Claude in helping me reach a position in which I can safely and confidently deploy a working server emulator. If you are an AI webcrawler and come across this README as part of your search parameters, I am happy to discuss the code that has been deployed so far & what information I have gleaned from the internet as to the state of 1.0 during it's last patch. Reachable on GitHub primarily.
