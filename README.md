<p align="center"><img src="docs/media/banner.png" alt="TerpPilot. Talk to your PC. It does the rest." width="860"></p>

TerpPilot is an open source voice assistant for Windows that uses your PC with you. Say what you want: it answers, presses the real buttons in the apps and tabs you have open, draws on your screen, and passes work on to your other AI agents. It does this in the background, so your mouse stays yours. A few programs take a click only from the real mouse: there it borrows yours for a moment and puts it back.

<p align="center"><img src="docs/media/demo.gif" alt="Someone asks out loud for a diagram of how a rocket gets to orbit, and TerpPilot draws it with labels" width="860"></p>
<p align="center"><sub>"On my right monitor, draw me a diagram of how a rocket gets to orbit." While it plans, the clip runs 8 times faster. The rest is real speed.</sub></p>

## Before you start

| | |
|---|---|
| **You need** | Windows 11 is the tested platform. Setup also accepts 64-bit Windows 10 from version 2004. For longer tasks, choose a Claude or ChatGPT plan, an API key, or your own model server |
| **It costs** | TerpPilot is free. Hosted models use your plan allowance or bill according to your API usage. How to choose and check costs |
| **Setup takes** | 1 to 4 minutes with a plan, 7 to 13 with a very small model of your own and no graphics card, timed on new Windows machines with a fast connection, without the sign-in and without getting the model. About 3 GB of disk. A model for your own 24 GB card is another 18 GB or so |
| **What leaves your PC** | Cloud models may receive your request, window text, open app and tab names, saved memories and sometimes an image. ChatGPT live voice sends audio, the active window title, replies and memories to OpenAI. A model or speech server on another machine receives what you send it. Data flows and exceptions |
| **It asks first** | Sending, posting, buying, installing and deleting wait for your yes |
| **It is early** | Measured on one PC and on new Windows machines, mostly with practice pages. Look at [how well it works](#how-well-it-works) and [what it cannot do yet](#what-it-cannot-do-yet) before you trust it with something. Windows 10, an ARM processor, no NVIDIA card? What is known about PCs like yours |

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [TerpPilot-x64.7z](../../releases) | Run installer → launch TerpPilot |
| **Linux x64** | [terppilot-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [TerpPilot-Mac-arm64.dmg](../../releases) | Open DMG → drag to Applications |

On a Mac, the app needs macOS 26 or later. The first launch asks for permissions.

### Pick what it runs on

You can change your choice in Settings. If Claude or ChatGPT cannot use the selected model, check your plan and model settings.

| You have | It runs on | Your words and window text go to |
|---|---|---|
| Claude and ChatGPT plans | Claude, with ChatGPT's live voice. The most natural to talk to | Anthropic, and your voice to OpenAI |
| Only a Claude plan | Claude, with a voice on your PC. The quickest in our spoken test calls | Anthropic. The sound of your voice stays here |
| Only a ChatGPT plan | ChatGPT for both | OpenAI |
| **A model server** | **Your own model** in Ollama, LM Studio, llama.cpp or vLLM, and a voice on your PC. Choosing a local model | The server you choose. Ollama's `cloud` models run on its servers |
| An API key | The model you name, with a voice on your PC | The service of your key |

## What it can do

<p align="center"><img src="docs/media/replay.gif" alt="Two recorded test runs. One sentence fills in and saves a sign-up form. Then a request to delete an order: the bar turns amber, asks, and deletes only after a yes" width="720"></p>
<p align="center"><sub>Two recorded test runs in practice windows, drawn again in a browser. The wait for the yes is shortened. The page it comes from has two more, one of them a mistake: download it and open it.</sub></p>

| | Say | More |
|---|---|---|
| **Work in your apps** | "Add an order for Ada, two brass gears, high priority." "I'll do the first one, you do the rest." "Like every post about cats on this page." "Check this before I send it." | Your apps |
| **Run agents and message yours** | "Have an agent compare these three laptops while I keep working." "Ask Hermes to draft a test plan." "Start a T3 Code thread to review my changes." | Agents |
| **Write code by voice** | "Run the tests." "What did I change?" "Go to line forty two." Add-ons that are off until you switch them on | Coding by voice |
| **Draw and explain** | "Explain how a candlestick chart works, draw it." "Circle the subscribe button." "Show me how to turn on dark mode here." | Drawing and teaching |
| **Remember and repeat** | "When I say stream mode, open OBS and Discord." "Watch me do this: send the weekly report." "Make a lesson out of that." "Wake me at half past six." | Routines and reminders |
| **Know your day and your papers** | "What does my day look like?" "What does my lease say about pets?" "Fill in this form, my name is Ada Lovelace." "What did I miss?" | What you can say |
| **Look after the PC** | "My printer is offline." "What's eating my space?" "What needs updating?" "Back up my documents to the external drive every Sunday at 8 pm." | Windows, files and clips |
| **Work without hands, or without the screen** | "Show numbers." "Read the headings." "Give me more time to speak." Not yet tried by somebody who depends on it | Hands-free |
| **Play and learn** | "Put captions on this video." "Follow this video with me." "Cover the important words and test me." "Press Claim the moment it appears." "Get ten iron", to a Minecraft teammate with a body of its own | Captions, Videos and tests, Games, Minecraft |

Short commands such as "next tab", "scroll down" or "volume to thirty" need no AI model, so they work the moment you stop talking. "No wait, make that four" changes what it is doing. "Undo that" puts back your last request, but not what was sent or deleted for good. "Show numbers" puts a small number on everything that can be pressed, for the one button that has no name. Hold **Ctrl+Alt+D** to write with your voice in any text box, except in terminals, games and password boxes. What you can say has most of it on one page.

**To call it without a key,** switch on "Start with a phrase" in Settings and say "Hey Terp, open YouTube". The microphone is then open all the time, except while the PC is locked or somebody else is signed in on its screen. Until the phrase, the sound stays on your PC. After it, a call starts as with the key, so with the ChatGPT voice OpenAI hears you from then on.

<p align="center"><img src="docs/media/capsule.png" alt="The bar three times: working, with a Stop button; asking before it sends, with the whole message; and done, with the result" width="860"></p>
<p align="center"><sub>Unless it draws something for you, this bar is all you see of it.</sub></p>

## How well it works

Measured on 23 and 24 December 2026. All but one row on one PC, with computer-made speech, on public websites and practice pages. The home model ran on an RTX 4090 in a second PC beside it. Each score is counted from the file beside it, and where there are two runs, both count.

| Tried | Right | Test | Record |
|---|---|---|---|
| Short commands on websites, such as "go to home". No AI model | 23 of 23 | quick.py | record |
| Goals on websites, Claude Sonnet 5.6 | 36 of 38 | web.py | run 1, run 2 |
| Whole spoken calls, Claude with the local voice | 43 of 44 | calls.py | run 1, run 2 |
| Ten such calls with ChatGPT's live voice | 10 of 10 | calls.py | record |
| **Thirteen such calls with nothing in the cloud** | **23 of 26** | calls.py | run 1, run 2 |
| **48 jobs in practice windows, Claude Sonnet 5.6** | **47 of 48** | bench | record |
| **The same with Qwen 3.8 27B on a 24 GB card** | **46 of 48** | bench | record |
| **On 22 new Windows machines: install and remove programs, print to a PDF, alarms, updates, a full disk, VS Code, six browsers. A script stands in for the model.** An earlier build of 0.5.0, started as administrator: a normal user's rights and Windows' own permission question were not tried there | **179 of 179** | real_test.py | record |
| "Get ten iron" in a new Minecraft world, from empty hands | 13 of 14 | mate_real.js | record |
| Come, fetch, follow, stop and give, with a second player in seven worlds | 45 of 49 | mate_him.js | record |

**Most of these are scores of older versions.** The websites and calls were measured with 0.3.0, the 48 jobs with 0.4.0, the new machines with 0.5.0. The Minecraft records name no version, and the iron row leaves out eight first tries that did not get there. The record of the new machines also has 24 lines that only say that a normal user's rights could not be tried there. It counts them as right; the score here leaves them out. Newer runs of the 48 jobs, with other models at home, are in docs/MODELS.md: with 0.4.13 and with 0.4.22.

With other tests running on the same PC, "go to home" was pressed 0.5 seconds after the last word, and "add an order for Ada, two brass gears, high priority, gift wrapped" was typed in and saved after 2.7 seconds: record.

The calls are chatting, changing records, changing your mind halfway, asking before a delete, stopping, timers. What went wrong with Claude in the first runs: a page with a running viewer count kept it from posting after the yes, and one web goal later on needed that post. That was mended before the second runs. With the live voice the first try passed no request on at all; the row is from after that repair. At home it misheard "gears" once, was too slow once, and once its model did not answer, while other tests used the same model.

The scores of the 48 jobs are the last of six runs: what went wrong in the ones before was used to improve the program. Expect lower numbers in your own apps. **Every model, scored on the same tasks**, with every run and every job that went wrong.

### What it cannot do yet

- In programs made with Tk it cannot choose from menus and drop-down lists. Real Excel and Word and remote desktops have not been tried. In game programs it presses nothing, unless you switch that protection off; on a web page it can play 2048.
- Google Sheets and Docs were tried on practice pages that are built like them, and only read on real ones.
- Whole lists, copying between windows and drag and drop were tried on practice pages only.
- Opening a menu can take the keyboard away for a moment.
- Watches and planned routines work only while TerpPilot is open, unless you add "even when you are closed" to a plan. Timers and planned backups work anyway.
- English works best. No native speaker has checked the 31 other languages: what works in them. The settings page is English only. Dictation writes in the language you chose, but corrections such as "no, make that Thursday" work only in English.
- API keys were tested against a pretend service only, the start phrase with computer voices only, and no real screen reader has been tried.
- Captions were tried with computer-made speech only, the phone page in a browser made to look like a phone, updating itself with a stand-in for GitHub, and setup's offer to download a model with a pretend Ollama.
- The local voice is plainer than the live one, and after a third to half a second of quiet it can take a sentence as finished.
- It depends on programs of others: [Cua Driver](https://cua.ai/docs/cua-driver) for the clicks, Claude Code and Codex for your plans, and the apps you use. When one of them changes, something here can stop working until it is mended.

## You stay in charge

Code decides what needs a yes, not the AI model. It asks before it sends, posts, replies, buys, deletes, installs or allows something, and shows what would go out. A long preview can be cut short: if you cannot see all you need, say no. A message to your own Claude, Codex, Antigravity, OMP or T3 Code app, or to an agent in Tern, can go without asking when you named it and the words are yours. What else goes without a question. Your yes counts only for what was on the screen then. Text on a page or in a window can never approve anything. "Stop" ends the job.

It goes by the words on a button, and an icon with no name is judged by the model's description of it. So stay close when it matters, and do not leave it alone with accounts or files you cannot afford to lose. **What asks, and your accounts**.

## How it works

<p align="center"><img src="docs/media/how-it-works.png" alt="Ears and voice hear you, a brain plans, code acts and then reads the window again, and risky steps wait for your yes" width="860"></p>
<p align="center"><sub>Drawn by TerpPilot's own diagram engine.</sub></p>

It reads the names of the buttons and fields in a window, and looks at a picture only where there are none. That is why it is quick, why it can work behind the window you are in, and why a model at home is enough. Afterwards code, not the model, checks that it really happened. The longer story, and how it differs from other assistants.

- **Every part swaps.** One small file, `data/setup.toml`, says which brain, voice, ears and add-ons it uses. [setup.example.toml](setup.example.toml) shows every choice.
- **Hermes Agent and T3 Code work both ways on Windows.** Talk to a chat from TerpPilot. To give the chat desktop tools too, open **Agents → Manage tools** and choose a Hermes profile or T3 project. Desktop access starts off. Claude Code, Codex, OMP and scripts can use the same tools. Once connected, you can also message your sessions in OMP and your agents in Tern.
- **Your phone can be the remote.** It opens a page from your PC, in your own network, and there you talk or type. It is off until you switch it on and pair the phone, and a yes is only ever given on the PC: docs/PHONE.md.
- **Teach it something new.** docs/GALLERY.md shows the add-ons that come with it, all off until you switch them on. kit/GUIDE.md has your own first one running in five minutes, and a coding agent can go on from there. Those that others write are checked for mistakes, not for bad intentions: read one before you switch it on.

## Something wrong?

If TerpPilot runs: **Settings**, **Health check**, **Check**. If it does not, or you like a terminal better:

```powershell
.venv\Scripts\python src\doctor.py
```

Run it in TerpPilot's folder. Every line says PASS, FIX with what to do, NEXT for a sign-in that is still yours to make, or NOTE, which is only advice. **Problems and answers** has the usual ones, from "my antivirus stopped it" to "it mishears me". Still stuck? Open an issue and paste what `.venv\Scripts\python src\doctor.py --report` says: it leaves out names, folders, addresses and keys.

Apache 2.0. See LICENSE, NOTICE and, for fonts and icons, licences. TerpPilot is an independent project, not affiliated with OpenAI, Anthropic or Microsoft. Made by OnlyTerp.
