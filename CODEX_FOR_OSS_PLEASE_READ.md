# Codex for OSS - Please Read

**AJ, Proteus Development | 15 December 2026**

I'm an independent developer maintaining two free, GPLv3 open-source projects. I've applied to [Codex for OSS](https://developers.openai.com/community/codex-for-oss), but the application only gave me the opportunity to link my GitHub work. My main development focus right now is actually a project distributed through CurseForge, and I want to make sure it gets considered as well.

I've built both projects with extensive help from Codex and ChatGPT. I would very much like to keep doing so, but the changes currently being rolled out to Codex access and usage allowances are putting that in doubt.

## Proteus Mountbound

[Mountbound](https://www.curseforge.com/wow/addons/proteus-mountbound) is an adaptive levelling, questing and reputation addon for World of Warcraft: Forever. Rather than simply following a fixed guide, it works out where a player should go next based on their actual progress.

I've built my own hand-curated quest database and routing system, with support for both factions, class quests, dungeon runs, travel, reputation and racial mount progression. It has three levelling modes and a telemetry system that helps me improve the quality of the underlying game data through testing.

The project is still in open beta, but things have started moving quite quickly.

- **203 downloads in approximately 16 days**, with seven public comments as of 15 December.
- **[Shortest Path Forever](https://www.curseforge.com/wow/addons/shortest-path-forever)**, an established navigation project with over 4.8 million reported downloads, has already implemented support for Mountbound alongside guides such as RestedXP, Guidelime and Dugi.
- **[Everloot](https://everloot.app/)** and Proteus have agreed to work together. Carlos and his team have offered to feature Mountbound on their website, review our source code and help with Spanish localisation. I've accepted all three offers and supplied the builds and Spanish assets. We're also discussing sharing our independently collected quest and telemetry data under CC BY-SA.
- **Seven additional languages** are in development. On 14 December, one localisation audit checkpoint covered 1,192 source records and 8,344 translations.

I'm particularly proud of the relationships we're building with other developers. Mountbound has only been publicly available for a little over two weeks, yet we're already working with established projects in the community. I want to build on that.

There is still plenty to do: improving the quest database, testing class-specific routes, refining navigation, reviewing translations and responding to player feedback. This is exactly the stage at which consistent development matters.

[Project and downloads](https://www.curseforge.com/wow/addons/proteus-mountbound) | [GPLv3 licence](https://www.curseforge.com/wow/addons/proteus-mountbound/license) | [Release history](https://www.curseforge.com/wow/addons/proteus-mountbound/files) | [Community feedback](https://www.curseforge.com/wow/addons/proteus-mountbound/comments)

## New Eden Sage

[New Eden Sage](https://github.com/ajayrs1231313-dot/New-Eden-Sage) is a desktop companion for EVE Online. It's a substantial TypeScript/Electron application covering character management, skill planning, ship fittings, market analysis, trade routes, industry and AI-accessible tooling.

Sage has its own automated release infrastructure and a substantial regression test suite. As recently as today, I worked with ChatGPT through my own local MCP development tools to fix persistent cache recovery, add regression tests, build the Windows installer and publish [v1.1.41](https://github.com/ajayrs1231313-dot/New-Eden-Sage/releases/tag/v1.1.41). The production build and all 141 standalone regression test files passed.

That's a fairly typical example of how I use OpenAI's tools in practice.

[Source code](https://github.com/ajayrs1231313-dot/New-Eden-Sage) | [GPLv3 licence](LICENSE) | [Releases](https://github.com/ajayrs1231313-dot/New-Eden-Sage/releases) | [Latest stability patch](https://github.com/ajayrs1231313-dot/New-Eden-Sage/commit/78708952ae56ba033b4dc070113ba0090b4c2db3) | [Regression tests](tests/page-state-persistence.test.cjs)

## Why I'm applying

Codex and ChatGPT have become an integral part of how I develop software. I use them for architecture, implementation, debugging, code review, database work, localisation, testing and releases. I've even built my own MCP infrastructure to integrate ChatGPT into my Windows development environment.

I make the engineering decisions, test the software and take responsibility for what I release. Working with these tools lets me accomplish far more as an independent developer than I could alone.

These are passion projects. I'm not a big name in the open-source world, and I don't have a development team behind me, but I think what I've accomplished with Codex and ChatGPT is a good example of what AI can do in the hands of a committed solo developer.

I'm not interested in churning out AI-generated software for the sake of it. I care about the quality of what I build. I test it, fix it, listen to feedback and work with other developers to make it better. The regression tests, regular releases and third-party integrations are tangible results of that approach.

I believe there is something valuable here for OpenAI, too. These projects demonstrate that AI-assisted development can produce substantial, carefully maintained software that people actually want to use. I'd love for them to become examples of what your tools make possible for independent developers, not examples of what happens when those developers can no longer afford to use them.

I've been a loyal paying OpenAI customer across two accounts, including the one associated with my application and Ajayrs1231313@gmail.com. I've stuck with ChatGPT and Codex through some fairly turbulent product changes, even when switching to a competitor such as Anthropic would have been the easier option. Rather than walk away, I invested my own time in building custom MCP integrations to give the AI better access to my development environment and make it a more effective engineering partner.

I'm also the father of a toddler. I spend my days looking after my little boy, and often spend up to ten hours developing at night. I have put an enormous amount of my own time into these projects because I believe in what this technology makes possible.

The real value of AI for me is not that it lets me write software I couldn't otherwise write. It is that it lets me build software at a pace that would otherwise be incompatible with being a father. My ambition is to build something exceptional that could give my son a better future, without sacrificing his childhood in the process. That is why I care so much about quality, and why continued access to these tools matters so much to me.

I'm not asking for preferential treatment because I've been a loyal customer. I simply hope that the commitment I've shown, both as a customer and as someone actively exploring what your technology can achieve, counts for something when you consider my application.

Both projects are free and open source, and I want them to stay that way. Unfortunately, as things stand, I don't believe I can afford to sustain the amount of development these projects require under the changes currently being rolled out. Without support, I will most likely have to substantially reduce development or stop altogether.

The timing is particularly difficult. Mountbound is gaining momentum, we've secured integration with a major project, we've agreed to collaborate with another development team, and people are beginning to use the software. I would hate to lose all of that progress just as things are taking off.

I appreciate that neither project has the adoption figures of some of the larger applicants. But I hope the programme can also help promising projects reach that point, rather than only supporting projects that have already got there.

Codex for OSS would give me a chance to keep building, maintain both projects, honour the relationships we've established and continue giving something back to the communities that use our software. API credits would also help me build out automated testing and data quality checks.

Thank you for taking the time to consider my application.

**AJ**
Proteus Development

[GitHub profile](https://github.com/ajayrs1231313-dot) | [CurseForge profile](https://www.curseforge.com/members/proteusdevelopment/projects)
