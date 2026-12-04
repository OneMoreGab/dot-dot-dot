<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img alt="dot-dot-dot: one recording and one script in. Cut, subtitled, branded videos in Chinese and English for every platform out." src="docs/readme/banner-light.svg" width="100%"></picture>

<p align="center">
  <img alt="Licence: PolyForm Noncommercial, commercial licence available" src="https://img.shields.io/badge/licence-PolyForm%20NC%20%2B%20commercial-315d93">
  <img alt="Python 3" src="https://img.shields.io/badge/python-3-315d93">
  <img alt="Node 18+" src="https://img.shields.io/badge/node-18%2B-315d93">
  <img alt="Status v0.1" src="https://img.shields.io/badge/status-v0.1-b3402f">
</p>

> *"You can't connect the dots looking forward; you can only connect them looking backwards."* (Steve Jobs, Stanford 2005)

## 1 · What it is

**A local video studio for one creator: you bring one recording and one script, and it gives back finished videos for every platform, cut, subtitled and branded, in Chinese and English, plus covers, post copy and a publish queue.**

Before, one talking-head video meant an evening in a timeline editor, then the same work again for the vertical version, the English version, ten cover sizes and ten post texts. Here an AI agent writes its decisions into a small JSON file ("put a big word on *温水煮青蛙*", "cut the first take"), and plain code renders everything from that file. You review 60 lines of text, not a timeline. Your recording never leaves your Mac.

<img alt="The dot-dot-dot studio, blueprint view: the sample project as a node graph, from the recording through the cut, the text and card layers, the assemble step and four renders" src="docs/readme/shot-main.png" width="100%">

<sub>Real screenshot of the studio UI (`python3 src/ui/server.py`) on the sample project in [`projects/2026-09-15-tangping/`](projects/2026-09-15-tangping/). Every node is one line of `edit.json` or `config/profile.json`. The renders show "not rendered" because the source recording is not in git.</sub>

## 2 · Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img alt="Architecture: you supply recording.mp4, script.md, voiceover.md and config/profile.json; the agent's judgement is written to edit.json and copy.json; the pipeline transcribes, plans, renders cards, assembles, packages and writes a speech report; out come 4 videos, covers and posts, and a publish queue" src="docs/readme/architecture-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img alt="One video in seven steps: drop in, transcribe, plan the cut, cards, assemble, package, publish" src="docs/readme/flow-light.svg" width="100%"></picture>

## 3 · Screenshots

| The edit plan and the timeline it produces | Choosing the cover |
|---|---|
| <img alt="Edit tab: edit.json on the left; on the right the timeline, source 148.7 s to final 131.9 s, with cuts in red and markers for big words, cards and sound effects, above the subtitle lines taken from the script" src="docs/readme/shot-a.png"> | <img alt="Cover tab: frame at 24 s, three title options, four variants each a font and a layout (editorial, swiss, photo, outline), for the Chinese and the English cover" src="docs/readme/shot-b.png"> |
| Left: the agent's plan, anchored to words of the script, never to seconds. Right: blue is kept, red is cut. | Pick a frame, a title and a font × layout. Every variant renders in every platform size. |

Cards the pipeline rendered for the sample (committed, offline HTML to PNG):

| Map card | Checklist card |
|---|---|
| <img alt="Map card: Strait of Hormuz, about 20 percent of the world's oil passes here, with a simple map and an arrow" src="projects/2026-09-15-tangping/work/cards/hormuz.en.png"> | <img alt="Checklist card: look for companies that are expensive to comply, strategically valuable, conservative hiring, decent to staff" src="projects/2026-09-15-tangping/work/cards/checklist.en.png"> |

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg"><img alt="8 pipeline steps, 9 platform adapters, 9 colour themes, 17 OFL fonts. In the sample the edit plan placed 10 cuts, 8 keyword pops, 3 picture-in-picture cards and 1 sound effect; 148.7 s became 131.9 s." src="docs/readme/stats-light.svg" width="100%"></picture>

### What each stage does today (v0.1)

| Stage | Done by | What you get |
|---|---|---|
| **Transcribe** | mlx-whisper, on your Mac | Every word with a time. Audio never leaves the machine. |
| **Plan the cut** | code + agent | Retakes removed (keeps the last take), long pauses tightened, subtitles from *your script* (not from speech recognition), big words, cards and sound effects placed by quoting the script. |
| **Cards** | HTML to PNG, offline | Map, quote, checklist, outro. One template, two languages. |
| **Assemble** | ffmpeg + libass | 16:9 and 9:16 from one 4K source (face-centred crop, punch-in on jump cuts, speed ramps), burned-in subtitles with keyword highlight, animated big words, lower-third title, outro, loudness-normalised voice, music, sound effects. |
| **Package** | HTML to PNG | Covers in every platform's size, post copy within each platform's hashtag limits, a hand-off README. |
| **Titles** | LLM, cheap tier | `copy.json` drafted: titles within limits, hook, body, hashtags, cover title options. You edit, never retype. |
| **Publish** | Playwright in *your* logged-in browser profile | A queue uploads video, cover and copy and sets the schedule, then stops before the final button until you confirm (or `auto_confirm`). The 9 adapters are unverified on real accounts so far. |
| **Monitor** | design + stubs | See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) §8. |

Sample: [`projects/2026-09-15-tangping/`](projects/2026-09-15-tangping/). A 149 s talking-head recording became 4 videos, 10 covers and 12 posts. The recording itself is not in git.

## 4 · Install

macOS on Apple Silicon (transcription uses mlx-whisper). Rendering and the studio also run on Linux.

```bash
git clone https://github.com/GabrielPower1969/dot-dot-dot.git
cd dot-dot-dot
brew install ffmpeg                       # Linux: apt install ffmpeg
npm install && scripts/make-sfx.sh        # Playwright (renders cards and covers offline) + CC0 placeholder sounds
python3 -m venv .venv && .venv/bin/pip install mlx-whisper   # on-device speech recognition

node src/steps/3-render-cards.js projects/2026-09-15-tangping   # render the sample's cards, no recording needed
python3 src/ui/server.py                                        # studio at http://localhost:7777
```

<img alt="Terminal: rendering the sample's cards writes ten PNGs (quote, hormuz, checklist in Chinese and English, four outro cards), notes that the requested background music is copyrighted and not bundled, then the studio starts on localhost:7777" src="docs/readme/terminal.svg" width="100%">

<sub>Real output from a fresh clone, long paths shortened to "…".</sub>

**Your own video:**

```bash
mkdir -p projects/2026-10-01-my-topic/source && cp ~/Movies/raw.mp4 projects/2026-10-01-my-topic/source/
cp projects/2026-09-15-tangping/{edit,copy}.json projects/2026-10-01-my-topic/   # then edit them
python3 src/build.py projects/2026-10-01-my-topic
```

Write `script.md` (what you wrote) and `voiceover.md` (what you actually said, outro included). Then let the agent draft `edit.json` (skill [`.claude/skills/video-edit`](.claude/skills/video-edit/SKILL.md)) and `copy.json` (skill [`video-package`](.claude/skills/video-package/SKILL.md)). [`src/build.py`](src/build.py) stops at the first failing step; every step also runs alone (see `package.json` scripts).

| You need | Version | Why |
|---|---|---|
| ffmpeg + ffprobe | with libass | Cutting, subtitles, mixing, both aspect ratios |
| Node.js | 18+ (tested on 23) | Playwright renders cards and covers; the publish queue |
| Python | 3 (tested on 3.12) | Pipeline steps and the studio server (standard library only) |
| mlx-whisper | latest | Transcription on Apple Silicon |
| An agent such as Claude Code | optional | Drafts `edit.json` and `copy.json` with the skills in `.claude/skills/` |
| An LLM API key | optional | Auto titles and translation; tiers in [`config/llm.json`](config/llm.json), keys from env only |

<details><summary><b>Publishing, fully automatic once you say so</b></summary>

```bash
node src/publish/queue.mjs login xiaohongshu      # once per platform: log in in the window that opens, close it
node src/publish/queue.mjs plan projects/<slug>   # one row per platform × language from copy.json publish_order + schedule
scripts/install-scheduler.sh                      # launchd: run the queue every 15 minutes
```

Each row uploads the right aspect, sets the cover PNG for that platform, pastes title, body and hashtags within the platform's limits, sets the schedule time and takes a screenshot. Then it either stops (`prepared`, waiting for your ✓) or submits (`posted`, URL in `receipts.jsonl`). `config/publish.json → auto_confirm: true` removes the wait. When a platform changes its page, the row becomes `needs_human` with a `*-FAILED.png`; fix one locator line in `src/publish/adapters/<platform>.mjs`.

</details>

<details><summary><b>Design system and covers</b></summary>

Covers are the creator's call. The **封面选型 / Cover** tab shows a 24-frame contact sheet, three title options, a font list ([`assets/fonts/fonts.json`](assets/fonts/fonts.json), all OFL: Noto Serif/Sans SC, Playfair Display, Inter, 得意黑, 站酷, 楷/行/草 …) and four layouts: `editorial` (paper panel, serif, one italic accent word), `swiss` (ink panel, light sans), `photo` (full-bleed, gradient), `outline` (YouTube classic). Every variant renders in every platform size plus a **120 px legibility strip**; you pick the winner.

Colours come from [`config/themes.json`](config/themes.json): nine palettes adapted from [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) (editorial: Ink Classic, Indigo Porcelain, Forest Ink, Kraft Paper, Dune, Midnight Ink; Swiss: IKB Blue, Lemon Green, Safety Orange). One theme per video drives cards, outro, pops, lower third, covers and the studio UI. 小红书 carousels and 公众号 cover pairs are delegated to that skill (installed separately, AGPL-3.0). Thumbnail rules and the tools evaluated are in [`.claude/skills/cover-design/references/thumbnail-rules.md`](.claude/skills/cover-design/references/thumbnail-rules.md).

</details>

## 5 · The architecture in plain words

Think of it as **a film crew where the director only writes notes**. The director (the agent) watches the rushes and writes a short note: "cut here, put this word on screen there". The crew (the pipeline) follows the note exactly, every time. The house style (fonts, colours, sound levels) is pinned on the wall once and never argued about again.

| Part | In plain words | Where in the code |
|---|---|---|
| Your style | Fonts, theme, cut rules, sound levels, outro. Set once, used for every video. | [`config/profile.json`](config/profile.json), [`config/themes.json`](config/themes.json) |
| The director's note | What to cut and what to show, written as quotes from your script, not seconds. | [`projects/…/edit.json`](projects/2026-09-15-tangping/edit.json), [`copy.json`](projects/2026-09-15-tangping/copy.json) |
| The crew | Eight steps: transcribe, plan, translate, cards, assemble, titles, package, speech report. | [`src/steps/`](src/steps/), run in order by [`src/build.py`](src/build.py) |
| The look | HTML templates for cards and covers, turned into PNGs by a headless browser. | [`templates/`](templates/) |
| The courier | Opens your own logged-in browser and fills in each platform's upload page. | [`src/publish/queue.mjs`](src/publish/queue.mjs), [`src/publish/adapters/`](src/publish/adapters/) |
| The window | The studio UI. It keeps nothing of its own; it reads and writes the same files. | [`src/ui/server.py`](src/ui/server.py), [`src/ui/index.html`](src/ui/index.html) |
| The agent's instructions | Skills for editing, packaging, covers, publishing and speech coaching. | [`.claude/skills/`](.claude/skills/), [`CLAUDE.md`](CLAUDE.md) |

**Follow one video:** you drop `raw.mp4` into `source/` with `script.md` and `voiceover.md`. Step 1 transcribes it on your Mac, every word with a time. The agent reads script and transcript and writes `edit.json`: keep the last take, a big word on *温水煮青蛙*, a map card at *伊朗扼守霍尔木兹海峡*. Step 2 turns those quotes into exact times in `work/plan.json` (148.7 s became 131.9 s in the sample). Step 3 renders the cards from `templates/`. Step 4 asks ffmpeg for four videos: 16:9 and 9:16, Chinese and English, from the same cut. Step 5 makes covers and post copy for each platform. Finally the publish queue opens each platform in your browser and stops before the last click.

**Why it is built this way:**
1. **Your style is config, not prompts.** Change `config/profile.json` once and every later video follows.
2. **Judgement is a JSON, not a video.** The agent never touches pixels, so you can read and fix everything it decided.
3. **Say *where* with words.** Anchors are quotes from the script, so a re-cut does not break them.
4. **One cut, two languages.** Timing lives once in `work/plan.json`; Chinese and English differ only in the text layers.
5. **Offline by default.** Rendering needs no network and no cloud editor. LLMs write words, never pixels you cannot check.

More: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (stages, data model, security), [`docs/PLAYBOOK.md`](docs/PLAYBOOK.md) (day-to-day work), [`docs/COMPETITIVE.md`](docs/COMPETITIVE.md), [`docs/ROADMAP.md`](docs/ROADMAP.md), [`docs/STATUS.md`](docs/STATUS.md), [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

<details><summary><b>中文速览</b></summary>

**一句话：** 一条录像 + 一份文稿 → 全平台成片。自动去重录、按文稿上字幕（不是 ASR 错字）、大字弹出、贴片地图、片尾 logo，横版 16:9 + 竖版 9:16、中文 + 英文，各平台尺寸的封面和文案，发布队列。录像只在本机处理，不上传。

**怎么装：** `brew install ffmpeg`，`npm install && scripts/make-sfx.sh`，`python3 -m venv .venv && .venv/bin/pip install mlx-whisper`。先跑样例：`node src/steps/3-render-cards.js projects/2026-09-15-tangping`；本地界面：`python3 src/ui/server.py`（http://localhost:7777）。自己的视频：`python3 src/build.py projects/<日期-主题>`。

**架构一句话：** 像只写便条的导演：agent 把判断写进 `edit.json`（位置一律用文稿原话做锚点，不用秒数），代码照着便条渲染；个人风格写在 `config/profile.json`，界面不存状态，和 agent 共用同一批文件。

- 样例：`projects/2026-09-15-tangping/`（《躺平》：149 秒素材 → 4 条成片 + 10 张封面 + 12 篇文案）
- 发布：每个平台登录一次，之后 `queue.mjs plan` 排队 + launchd 定时跑；默认到最后一步停下等你确认，`auto_confirm` 打开就全自动。9 个平台适配器还没在真实账号上验证。
- 封面由你选：选帧、选标题、选字体、选版式（编辑纸面 / 瑞士 / 照片 / 描边），每个变体出全平台尺寸 + 120px 缩略对比；九套配色主题，一条视频一套。
- 想改风格 → 改 `config/`；想改这条片 → 改 `edit.json`；想加平台 → 加一行 `config/platforms.json` + 一个适配器。

</details>

<sub>Source-available: free for personal and non-commercial use under the PolyForm Noncommercial License 1.0.0; business use needs a commercial licence. See [LICENSE.md](LICENSE.md) and [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md). Fonts: SIL OFL 1.1. Bundled placeholder sounds: CC0. · © 2026 Gabriel Chen · Christchurch, New Zealand</sub>
