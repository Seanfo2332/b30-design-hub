# Credits and licences

B30 Design Hub collects work by other people. Every component below keeps its author's licence,
which is stored next to it under `plugins/<plugin>/THIRD_PARTY/` (or at the plugin root for
whole-plugin mirrors). The hub's own original work is MIT licensed; see `LICENSE`.

| Plugin | Component | Author | Licence | Pinned commit |
|---|---|---|---|---|
| design-core | [impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache-2.0 | [`d94baf8`](https://github.com/pbakaus/impeccable/commit/d94baf8aebc4a470f0e81cddcb0795d7bf4b76a8) |
| design-core | [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Next Level Builder | MIT | [`ad81b31`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/commit/ad81b313fe9708039bde40a286605540bab736e9) |
| design-core | [frontend-design](https://github.com/anthropics/claude-plugins-official) | Anthropic | Apache-2.0 | [`6690391`](https://github.com/anthropics/claude-plugins-official/commit/669039194fe272fe458c3c112cb6441b6dcc25a2) |
| motion | [gsap-skills](https://github.com/greensock/gsap-skills) | GreenSock | MIT | [`aed9cfd`](https://github.com/greensock/gsap-skills/commit/aed9cfd3277740755f6bfc1155c7aa645403b760) |
| threejs | [threejs-graphics](https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills) | Scott Sun | MIT | [`9384ecd`](https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills/commit/9384ecd3073733427b21748eb07d10b288142392) |
| threejs | [threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | Majid Manzarpour | MIT | [`8cbda8b`](https://github.com/majidmanzarpour/threejs-game-skills/commit/8cbda8bbfeb9b47b4c683bc32edb9bf04e3e16e2) |
| web-visuals | [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | Affaan Mustafa | MIT | [`4adeee6`](https://github.com/affaan-m/everything-claude-code/commit/4adeee6732a12d1540f49a4d50a38ce8c97f9a53) |
| ai-site-brand | [higgsfield-skills](https://github.com/higgsfield-ai/skills) | Higgsfield AI | MIT | [`2700040`](https://github.com/higgsfield-ai/skills/commit/27000402070db19d958789d05b3b52b6f4718d7c) |
| rea | [rea](https://github.com/morluto/rea) | morluto | MIT | [`926cb8e`](https://github.com/morluto/rea/commit/926cb8ea251606d3a1684469cc471c601edcc57d) |
| unslop | [unslop](https://github.com/heydamir/unslop) | Damir Sokolovsky | CC-BY-4.0 | [`8091f22`](https://github.com/heydamir/unslop/commit/8091f22aaf303843caf45528541f746b4767e3de) |
| modern-web-guidance | [modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Google Chrome | Apache-2.0 | [`9eb7c28`](https://github.com/GoogleChrome/modern-web-guidance/commit/9eb7c2884b645e85d6da1731fcaa96f5146f01a6) |
| floorplan | [floorplan](https://github.com/haydenschmitty/floorplan) | Hayden Smith | MIT | [`94f81b4`](https://github.com/haydenschmitty/floorplan/commit/94f81b463b7617e06d873ac71323ce71644c8399) |
| craft-anything | [craft-anything](https://github.com/storytold/craft-anything) | ArtCraft Team and the Craft Anything contributors | MIT OR Apache-2.0 | [`aae947d`](https://github.com/storytold/craft-anything/commit/aae947d7d55254db03ca3f140ee5468b7ef6d537) |
| open-motion | [open-motion](https://github.com/Yuan-ManX/open-motion) | Yuan-Man | MIT | [`bd4287f`](https://github.com/Yuan-ManX/open-motion/commit/bd4287fe5e66aad6bf1a2541ff705d68dba35129) |

## Notes

- **impeccable**: Only the skill folder is included. The upstream plugin's hooks and its four bundled agents are not, so automatic checks after each edit are off. The skill falls back to its documented degraded mode. Install the full upstream plugin if you want them.
- **frontend-design**: Anthropic does not endorse or sponsor this hub.
- **rea**: Only the skill is included. The upstream plugin also registers an MCP server with a large tool set; this hub does not.
- **unslop**: Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The material is copied without changes.
- **modern-web-guidance**: Mirrored whole, minus CI files. Google and Chrome do not endorse or sponsor this hub.
- **floorplan**: Mirrored whole, minus CI files and tests, byte for byte so its CHECKSUMS.txt still verifies.
- **craft-anything**: Only the skill text is included, renamed from the file names used inside the upstream setup crate. The ArtCraft name and logos are trademarks and are not included.
- **open-motion**: Nothing is copied. The skill in this plugin is an original guide written for this hub.
