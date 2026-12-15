# Codex for OSS — Please Read

**Prepared:** 15 December 2026

**Maintainer:** [ajayrs1231313-dot](https://github.com/ajayrs1231313-dot) / [ProteusDevelopment](https://www.curseforge.com/members/proteusdevelopment/projects)

This statement documents two independently maintained community software projects, their use of OpenAI's development tools, and the practical impact that sustained Codex access could have on maintenance. It is supplementary information for the [Codex for Open Source program](https://developers.openai.com/community/codex-for-oss), not a claim of acceptance or a substitute for the formal application.

## 1. Proteus Mountbound — GPLv3 open-source software

Mountbound is a free, actively developed Lua addon for World of Warcraft: Forever. Its goal is to provide adaptive level 1–60 questing and navigation for both factions, with routes based on the player's actual progress rather than a fixed sequence.

**Public evidence (snapshot, 15 December 2026):**

| Item | Evidence |
| --- | --- |
| Distribution and downloadable source | [CurseForge project](https://www.curseforge.com/wow/addons/proteus-mountbound) |
| Licence | [GNU General Public License v3](https://www.curseforge.com/wow/addons/proteus-mountbound/license) |
| CurseForge project ID | 1835821 |
| Downloads | 203 cumulative downloads within approximately 16 days of public listing |
| Community engagement | [7 public comments](https://www.curseforge.com/wow/addons/proteus-mountbound/comments) |
| Latest published version at this snapshot | [0.7.11 Open Beta, 11 December 2026](https://www.curseforge.com/wow/addons/proteus-mountbound/files/10206922) |
| Public release history | [Versioned releases and changelogs](https://www.curseforge.com/wow/addons/proteus-mountbound/files) |
| Independent ecosystem integration | [Shortest Path Forever](https://www.curseforge.com/wow/addons/shortest-path-forever) explicitly documents Mountbound guide-following support |

Downloads count distribution events, including updates; they are not a count of unique users. The project is young, and the figures are evidence of early adoption rather than large-scale market penetration. Shortest Path Forever is an independent project, not a claim that its users all use Mountbound.

### Growing momentum and ecosystem relationships

Mountbound is at a formative stage of adoption, not a stagnant or abandoned project. Within approximately 16 days of its public listing, it had reached 203 cumulative downloads, attracted public feedback, and secured documented compatibility with an established independent navigation addon. These are modest absolute numbers, but significant milestones for a newly released, independently maintained beta.

- **Established third-party integration:** [Shortest Path Forever](https://www.curseforge.com/wow/addons/shortest-path-forever), a project with a reported cumulative download count in excess of 4.8 million, explicitly lists Mountbound among its supported guides alongside established names such as RestedXP, Guidelime and Dugi. This is evidence of recognition by a substantially larger project, not a claim that its download count represents Mountbound users or a formal endorsement.
- **Agreed collaboration with Everloot:** Proteus Mountbound and [Everloot](https://everloot.app/) have agreed to collaborate. Everloot has offered, and Proteus has accepted, three concrete commitments: featuring Mountbound in Everloot's community addon directory, reviewing Mountbound's source code, and reviewing its Spanish localisation with Everloot's Puerto Rico-based team. Spanish assets and release builds have already been supplied; listing artwork and description are being prepared. Both maintainers have also expressed interest in sharing independently collected quest and telemetry data, with Proteus offering CC BY-SA-compatible licensing where it holds the necessary rights and flexible export formats. The details of data exchange and verification remain to be finalised. This is an agreed developer collaboration already under way, not merely speculative outreach.
- **Broader community reach:** The maintainer has undertaken creator and developer outreach and is working on seven additional language localisations, with the aim of making Mountbound accessible beyond its initial English-speaking audience. Outreach is not counted as endorsement.

The timing of the Codex access changes is particularly consequential. Mountbound has begun to gain community traction and establish relationships with other developers precisely when continuity of maintenance, compatibility testing and responsive development matters most. Support through Codex for OSS would help preserve this emerging momentum, rather than merely subsidise an already established project. Without sustainable development access, there is a material risk that progress and these opportunities for collaboration will be interrupted before the project has had a reasonable chance to mature.

### Technical scope

- Adaptive quest routing, prerequisite tracking, faction reputation and mount progression.
- Speed, balanced and lore-oriented levelling modes.
- Class-specific quest handling, dungeon eligibility, quest pickups and route resumption.
- Integration with independent navigation software, including multi-modal in-game travel.
- Gameplay telemetry and player-led testing to identify routing and data defects.
- Internationalisation and ongoing linguistic quality assurance across seven additional languages.

### Current maintenance priorities

- Improve the accuracy of quest prerequisites, objective locations and route selection through live testing.
- Expand regression coverage for class-specific progression and travel edge cases.
- Audit and correct localisation records without changing identifiers or established NPC names.
- Respond to community reports, maintain compatibility with upstream navigation releases, and publish tested updates.

An in-progress localisation checkpoint reported by the maintainer on 14 December contains 1,192 source records and 8,344 translations across seven languages. This describes development work in progress, not a claim that the entire translation package has been audited or released.

## 2. New Eden Sage — GPLv3 open-source software

[New Eden Sage](https://github.com/ajayrs1231313-dot/New-Eden-Sage) is a desktop companion for EVE Online, combining character data, fittings, market analysis, industrial planning, navigation and AI-accessible tooling.

Sage has a public GitHub repository and public releases. The project's original code is licensed under the [GNU General Public License version 3 only (GPL-3.0-only)](LICENSE). Third-party rights and licences remain unchanged. Sage's public GitHub history documents its engineering and release activity.

### Recent independently inspectable engineering evidence

On 15 December 2026, ChatGPT assisted with a focused Sage stability update using the maintainer's local Windows development environment and GitHub publishing workflow.

- [Release v1.1.41](https://github.com/ajayrs1231313-dot/New-Eden-Sage/releases/tag/v1.1.41)
- [Source commit](https://github.com/ajayrs1231313-dot/New-Eden-Sage/commit/78708952ae56ba033b4dc070113ba0090b4c2db3)
- [Persistence regression tests](tests/page-state-persistence.test.cjs)

The update addressed incomplete cache files left by failed disk operations and corrupt entries crowding out valid recent cached results. It introduced fault-injection regression checks. The production build and all 141 standalone regression test files passed; the Windows installer and updater metadata were packaged, uploaded and verified. A fresh installation smoke test and new Linux/macOS installer builds were not verified in that session.

## 3. How Codex and ChatGPT are used

The maintainer uses Codex and ChatGPT extensively across both projects as an engineering collaboration workflow rather than simply for occasional code snippets. Work includes:

- Implementation and debugging in existing Lua and TypeScript/Electron codebases.
- Architecture discussions, planning, code review and iterative troubleshooting.
- Quest database quality assurance, localisation and preservation of established data conventions.
- Regression test development, build verification, release packaging and documentation.
- Review of community feedback and compatibility requirements.

The maintainer defines requirements, makes engineering decisions, tests real gameplay behaviour and directs releases. AI assistance accelerates this work but does not replace maintainer accountability.

## 4. Why sustained OSS support would matter

Mountbound is maintained by an independent developer and distributed free of charge. Its ongoing engineering requirements are substantial relative to its early community size. Development and verification frequently involve lengthy sessions and repeated repository-wide or data-wide checks.

Sustained Codex access would support both GPLv3 projects through more continuous defect triage, localisation review, automated regression checks, compatibility maintenance and reliable release preparation. It would allow the maintainer to spend more time on substantive engineering and testing instead of working around usage interruptions. If API credits were available, the intended OSS use would be bounded quality-assurance and maintainer automation with human review before publication.

We welcome consideration of both projects under the program's provision for projects that are important to their ecosystem but do not yet meet conventional popularity thresholds. Mountbound's early uptake and integration with another addon, together with Sage's public release history and regression suite, provide a practical basis for evaluating that contribution.

### Immediate sustainability risk from changes to Codex access

The maintainer reports that the changes to Codex access, usage allowances and effective development costs currently being rolled out are likely to make continued active development and maintenance of both projects financially and practically unsustainable at their present scope. This is not simply a request for greater convenience or faster development: without an affordable way to sustain the necessary engineering workload, the maintainer expects that development may have to be suspended or substantially curtailed. As an independent maintainer of free open-source software, the maintainer cannot realistically absorb the anticipated increase in ongoing tooling costs.

Access through Codex for OSS could therefore make the difference between these projects continuing to receive fixes, compatibility updates and improvements, and active development becoming unviable. This is the maintainer's assessment of the impact of the rollout, not a claim that the projects have already ceased development or that future pricing and allowances are certain.

## 5. Verification and contact

- [Mountbound project, licence and live download count](https://www.curseforge.com/wow/addons/proteus-mountbound)
- [Mountbound public release archive](https://www.curseforge.com/wow/addons/proteus-mountbound/files)
- [ProteusDevelopment maintainer profile](https://www.curseforge.com/members/proteusdevelopment/projects)
- [Shortest Path Forever integration documentation](https://www.curseforge.com/wow/addons/shortest-path-forever)
- [Sage repository and maintainer profile](https://github.com/ajayrs1231313-dot/New-Eden-Sage)
- [Sage release history](https://github.com/ajayrs1231313-dot/New-Eden-Sage/releases)

The maintainer can be contacted through the public project profiles. Metrics are dated snapshots and may change. This statement does not imply endorsement by OpenAI, CCP, Blizzard or any other organisation.
