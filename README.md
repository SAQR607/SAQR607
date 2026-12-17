<picture>
  <source media="(prefers-color-scheme: dark)" srcset="header-dark.gif">
  <source media="(prefers-color-scheme: light)" srcset="header-light.gif">
  <img alt="Ibrahim Ahmed: automation systems that keep running" src="header-light.gif" width="100%">
</picture>

# Ibrahim Ahmed

I build automation systems that keep running after I hand them over: content pipelines that publish on a schedule, AI agents wired into real workflows, and small internal tools that replace manual work. Most of it is Python and JavaScript in GitHub Actions, calling LLMs and APIs. The test I care about is whether a system still runs a month later with nobody watching it.

### What I've shipped

- **[auto-kids-video-automation](https://github.com/SAQR607/auto-kids-video-automation)**: an autonomous kids' YouTube pipeline. Groq writes the script, Kokoro speaks it, Pillow and FFmpeg render the animation, QC gates every output, then it publishes and reports to Telegram. It runs on a schedule in GitHub Actions and has published a live channel, [Fernwood Friends](https://www.youtube.com/@FernwoodFriends).
- **[salem-medical-ledger-app](https://github.com/SAQR607/salem-medical-ledger-app)**: a monthly finance ledger for a medical practice. Multi-user logins with per-user data isolation, records encrypted with PBKDF2 and AES-256-GCM, a Telegram bot for daily entries, and a private Git repo as the datastore. [Live here](https://saqr607.github.io/salem-medical-ledger-app).
- **[traffic_shield7](https://github.com/SAQR607/traffic_shield7)**: the marketing site for a cybersecurity startup, built with React, three.js and Tailwind.

### Elsewhere

[saqr7.tech](https://saqr7.tech/) · [LinkedIn](https://www.linkedin.com/in/ibrahim-ahmed-saqr7) · ibrahimsaqr607@gmail.com
