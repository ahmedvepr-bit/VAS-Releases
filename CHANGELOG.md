# Changelog

## 1.0.1 — 2026-12-25

VAS on other graphics cards.

### Fixed
- Without an NVIDIA card no video could be exported. The processor now encodes it, in New Video, Pro Edit, Copy Style and Studio.
- AI pictures, songs and AI video ran out of memory on cards below 16 GB. With little free graphics memory they now work in parts: pictures and AI video from 8 GB, songs from 6 GB. This also helps when a game or another program uses the card.
- Pictures and songs were chosen for download on cards that could not run them. A part this card cannot run can no longer be chosen, in the Setup Wizard, Models, Studio, Music and Settings, and the reason is shown.
- On a slow PC a tall order card in the chat could open at its end instead of its beginning.
- When the online voices' service was down during the setup, the offline voices were not installed either.
- The message for PCs without an NVIDIA card says what works and what does not.

### Added
- The installer's download page and the README say what each graphics card can do.
- `app\dev\test_cards.py`: six kinds of graphics card, and video export without one.

## 1.0.0 — 2026-12-25

The first public release. It contains everything up to 0.13.0; what changed since 0.12.0 is listed under 0.13.0.

### Added
- The licence of VAS (LICENSE.txt, English and Arabic): free to use, all rights reserved. The installer shows it, and also brings the texts of the LGPL and GPL for the parts that need them.
- `.gitignore` that lets only the program into the private code repository: no chats, videos, models or settings.
- The installer and the Setup Wizard say exactly how much is downloaded and how much disk space is needed, for every part and in total (needed parts 16.5 GB, everything 63 GB). Every AI model that fits the graphics card and the disk is chosen from the start.
- Settings > Updates finds new versions of VAS itself, downloads the installer, compares its SHA-256 and installs it after you agree. Data, models and videos stay.
- Music, Marketing and Copy Style have their own chats next to the page, like the other tabs. The Marketing chat can change a post of the open campaign.
- The Agent can plan a marketing campaign, with a market study first.
- `app\dev\test_review.py`: types real requests into the chats, starts the orders and measures the finished files.

### Fixed
- An answer could stay empty when the model was offered functions, for example a script for a Short. It now answers without them.
- A plain question that mentions YouTube no longer turns into a table of channels, and a short follow-up question keeps its subject.
- "Without sound" makes a silent clip; before, it ordered a video with a voice. Asking for successful videos looks them up instead of ordering a new one, and view counts are never made up.
- The Marketing chat said a post was shorter although it had not changed. A campaign made by the Agent uses only what you said, in the language of your request, and is made once.
- Presentations have the number of slides you asked for and a title about the subject. A web page asked of the Agent is always a real page.
- Chinese words the local model slips into an answer are translated.
- A remembered language preference no longer decides the language of the answer to a question in another language.

## 0.13.0 — 2026-12-25

A Marketing tab, faster research and better tools.

### Added
- Marketing: describe once what you sell. **Market study** reads live pages and links every fact and price to its page. **Campaign** writes the message and the posts for each platform with a calendar, and saves it as Excel. **Numbers** works out profit, return and break-even, also from an ads file (Meta, TikTok, Google). A post can go to AI Image or New Video with one click. Nothing is posted.
- Marketing checks itself: a price that is not on its page is removed, promises you never made are taken out, and numbers or promises that remain are marked on the post.

### Changed
- Web research is faster: all queries go out together, engines that answered recently come first, and one slow engine no longer holds up the answer. In a test with four questions the whole research took 30 seconds instead of 47.
- yt-keywords takes the script file directly, and secure-review also finds commands made from what a user types.

### Fixed
- Excel files of the Agent mixed units, for example daily customers without the days of the month. Three test sheets now have the right profit; before, two of them were wrong.
- Data use of helper threads could be counted under the wrong heading.

## 0.12.0 — 2026-12-25

Ready to be shared: licences and guides.

### Added
- The Setup Wizard shows the licence of every part next to its size, and opens the full list.
- THIRD_PARTY_LICENSES.md: what may be shared, what needs attribution, and what to solve first. `app\dev\licenses.py` renews its tables.
- README.md, README.ar.md and docs\install.md with pictures. The notes for developers moved to docs\DEVELOPMENT.md.

### Changed
- New installations get the English offline voice "ljspeech" (public domain recordings) instead of "lessac", whose recordings have a research licence. A voice that is already installed stays.

### Fixed
- The list in Settings was squeezed when another page opened a section directly.
- New Video still said that VAS never uploads anything. Since 0.10.0 it can, when you press Publish.

## 0.11.0 — 2026-12-25

Windows control, and a Code tab that proposes before it changes.

### Added
- Windows agent (Settings > Agents and publishing), off by default: works programs on your own list only, only when a chat message asks for it, and asks before every click or text that changes something. Passwords are never typed. Command windows and VAS itself cannot be put on the list.
- Ctrl+Alt+Esc stops every agent, also when VAS is not the window in front. The Stop button at the top does the same.
- Code tab: the assistant's changes wait as proposals. Each file shows its diff with Apply and Reject.
- Apply can save the change in git. VAS asks before it starts a git history in a folder, and leaves a commit you are preparing alone.
- Run tests button: tests run in a copy that already has the proposed changes.
- Every step of the Windows agent, and every Apply and Reject, is in logs\agent-<date>.txt.

### Fixed
- Two saved changes within the same second shared one Undo step, so Undo took both back.

## 0.10.1 — 2026-12-25

Seven new skills. They work in VAS and in Claude Code.

### Added
- shorts-finder: the best 30-60 second moments of a long video file, cut into vertical Shorts with captions files.
- dub-video: transcribes, translates with the local model, speaks with a new voice in the original timing.
- thumbnail-maker: three thumbnails from a video and a few words.
- yt-keywords: titles, tags and description from a script, checked against what people type into YouTube.
- yt-analytics: reads a YouTube Studio CSV export and says what worked.
- rust-plugin-helper: Oxide plugins with your rules (English-only code and UI, your own UI library, which it copies from your plugin; VAS does not contain it).
- secure-review: finds keys, private data and risky code before you publish.

### Changed
- Shorter descriptions of the older skills, so the list of 30 stays within its budget and keeps its Arabic words.

## 0.10.0 — 2026-12-25

Agent features, and publishing when you ask for it.

### Added
- A microphone in every text box: press it, speak Arabic or English, and the text appears. Recognised on this PC (faster-whisper); the recording is deleted right away. It can be switched off.
- Upload to YouTube with your own Google client (YouTube Data API v3). A card shows title, description, tags, thumbnail, privacy and time; nothing is uploaded until you press Publish. The guide is in Settings > Agents and publishing.
- Browser agent for TikTok and Instagram, off by default: a browser of VAS's own fills in the upload page and stops before the last button. You sign in yourself; it types no passwords.
- A stop bar stays on top while an agent works.
- VAS opens the last project or chat after a restart or a crash. It can be switched off.
- Library: Copy path beside Open.
- Every agent action is written to `logs\agent-<date>.txt`, without keys or passwords.

### Fixed
- Caption times: a word whose end was heard too early made the next one start up to half a second early. The border now moves to the real gap between the two words.

### Tests
- The caption time test makes three recordings and judges the middle one, because the voice differs from run to run. The limits are unchanged. Measured before the fix: 3 of 10 single recordings were outside them, so the
  18 of 18 of version 0.9.0 was partly luck.
- The stability test chose golden cases by their position and stopped early after new cases were added; it now runs to its end.

## 0.9.1 — 2026-12-25

Pictures that fit the text.

### Added
- New Video compares every stock picture and clip with the sentence of its scene (CLIP ViT-B-32, on this PC, on the processor). Below the threshold the next search words are tried; when nothing fits, VAS draws
  the picture or takes the closest one. Every scene shows its score. The threshold and the switch are in Settings > Video. The model (0.6 GB) is downloaded only when you press the button.
- Optional second look (off): qwen2.5vl:7b describes the chosen picture and can refuse it. Its download is in Models.
- When the safety check refuses a picture it says what it looks for, how sure it was and from where it refuses. The wording can be changed there and tried again. Changed wording goes through the same check.
- Tests: picture matching, and AI video from a picture you chose.

## 0.9.0 — 2026-12-25

Pro Edit 2: a real timeline, cuts on the beat, and a Copy Style that copies more than numbers.

### Added
- **Timeline** in Pro Edit with a video, a caption and a sound track. Drag a shot to move it, drag an end to trim it; captions and music are moved and trimmed the same way. Drag on the ruler to mark a stretch,
  then cut it out or keep only that. Split (S), remove (Delete), undo (Ctrl+Z), redo (Ctrl+Y), zoom (Ctrl + wheel). The preview plays the footage as it is cut, before the video is made.
- **Cut on the beat** can be switched on and off. Beats are found with librosa.
- **Copy Style** also copies the colours (as a colour table made for your footage), the place, size, colours and box of the captions, and dissolves between shots. Every style card shows the rhythm of its example.
- New change between shots: Dissolve.
- Three golden tests: cuts on the beat, style copy, Arabic caption timing (18 in all).

### Changed
- Captions of New Video: the known text is placed on the sound word by word. On the Arabic test voice the average error went from 77 to 46 thousandths of a second, the largest from 0.85 to 0.13 s.

### Fixed
- Beats of some songs were counted twice as fast.
- With the footage's own sound, moving the first cut to a beat shifted the sound against the beats.
- In Arabic, choosing a scene or a shot from outside its list did not mark it in the list.
- The text on a cover could be cut off at the top.
- A question card or a finished step could go missing while the computer was busy.
- The Code tab agent sometimes only described a change instead of making it, or looked for the project inside itself.

## 0.8.5 — 2026-12-24

New interface, part 2: every tab is rebuilt with the shared components of 0.8.4.

### Added
- **New Video** is a wizard of four steps (Idea, Script, Voice & visuals, Preview & publish) with a preview at the side that plays the scenes before the video is made.
- **Studio**: a gallery of the results beside a settings panel that can be closed.
- **Music**: a card for every song with a play button and its waveform; the four sources are buttons at the top.
- **Pro Edit** and **Copy Style**: a large preview at the top and a place for the timeline below it. Editing on the timeline comes in 0.9.0.
- **Chat**: kind of answer, language, local model and attachments are in one message box. Every answer says at the top who wrote it; its sources open as a card below it.
- **Code**: a file tree, an editor with Save (Ctrl+S) and the last changes below it.
- **Skills**: cards with a description, on/off and Export, and a search.
- **Models**: a card for every model, also AI pictures, songs and video, with "Fits your GPU", and one download queue.
- **Library**: projects and everything made with VAS in one gallery, with a filter by type and a search. Scripts exported from a chat are listed too.
- **Settings**: a list of categories and a search through all settings.
- Every tab says what to do first while it is empty.

### Changed
- Downloads run one after another instead of side by side.
- Colours and text styles come from the theme file only; no page sets its own.

### Fixed
- Numbers and units changed places inside Arabic sentences on the model cards.
- The sliders and round option buttons did not follow the chosen accent and shape.
- "&" in the name of a step or filter showed as an underlined letter.

## 0.8.4 — 2026-12-24

New interface, part 1: the foundation. The tabs themselves are unchanged and open inside the new window; they are rebuilt in the next version.

### Added
- **Sidebar in four groups**: Create (Home, New Video, Studio, Music), Edit (Pro Edit, Copy Style), Assist (Chat with the Agent inside, Code, Skills), System (Library, Models, Connections,
  Settings). It folds to icons (Ctrl+B), and by itself in a narrow window. In Arabic the whole window is mirrored.
- **Home**: "What do you want to make?", cards for a video, a Short, a song and a picture, recent projects, and what is running now.
- **Ctrl+K**: finds tabs, actions, projects and settings, in English and Arabic.
- **Jobs drawer** (Ctrl+J): every long task (video, voice, AI clip, picture, song, edit, download, Agent) with its steps, Cancel and Open output.
- **Copy Style** has a page of its own: measure a video, keep the style, use it in Pro Edit.
- **Light theme**, size of the program 90-125 %, and "Reduce motion" in Settings > General.
- Fonts IBM Plex Sans Arabic and Inter, Lucide icons. `THIRD_PARTY_LICENSES.md` lists the licences.

### Changed
- Studio holds AI Video and AI Image. Library holds the projects. Skills, Models and Connections moved from Settings to the sidebar; Memory stays in Settings.
- The status bar shows graphics card temperature, video memory, model, Thermal Guard, data used today and Local/Online.
- The question card before a job uses the new controls.

### Fixed
- The theme accent you choose now also colours the icons and links, and is made lighter or darker where text would be hard to read.
- A job that ended within a moment of being started could finish unnoticed, so its page went on waiting.

## 0.8.3 — 2026-12-24

### Added
- **Settings > Online**: optional free online help for the Chat tab, **Off** by default, with "Ask me each time" and "Automatic". Order: Groq, OpenRouter (only models whose name ends in
  ":free"), Gemini Flash. Keys are kept in Windows Credential Manager only.
- It is used only when the local model needs more than 90 seconds, gives no usable answer twice, or the text is too long for it. The local model goes on writing meanwhile; the first
  complete answer counts. A pause of Thermal Guard does not stop online help.
- **Try online** under the newest answer: a second answer from a provider; the local one stays.
- Memory, files, projects, saved pages and earlier answers made with them are never sent without your approval for that one request. The question shows what it is about, with three
  choices. Code, Agent, pictures, video, voice and music stay local.
- Every answer says who wrote it ("Local · qwen3:14b" or "Groq · gpt-oss-120b"). **Settings > Data Usage** counts the requests of each provider and shows what is left, as far as the provider
  reports it.
- When a provider's free limit is used up, the next one is asked; when all are, the local answer is used and VAS says so.

### Notes
- Gemini 2.5 Flash is closed to new accounts, so VAS uses the free Flash models offered now (3.8, 3.6, 3.5 Flash-Lite). The providers' own lists of models are read once a day.
- Answers from before this version count as private, because VAS did not record what they were made with.

## 0.8.2 — 2026-12-24

### Added
- **One card before anything is made** ("What I understood / I still need to know"), the same in Chat, New Video, AI Video, AI Image, Pro Edit and Music. Idea, language, length, voice,
  platform, source and the other settings can be changed on it. Only its **Start** (or the word "start" in the chat) makes something; pictures, songs and making a video or an edit again now
  wait for it too.
- **Intent router**: every chat message is sorted (chat, prompt, video, picture, music, code, question) before any function is offered. Clear messages are sorted by rules, open ones by the
  local model. "How do I make a video?" is a question, "write a script for a video" is a text, "no video, only a cover" is a picture.
- **Settings > Glossary** (`config/glossary.json`): what your words mean ("رست" = the game Rust, "سيرفر" = a game server). Read by the router, the chat, the Agent, scripts, pictures and clips.
- Five more fixed requests in Settings > Diagnostics (15 in all).

### Changed
- New Video, Pro Edit and Music follow the language you write in until you choose one.
- "Ask me about the details first" now also exists in AI Image, Pro Edit and Music. Switched off, the card appears at once without questions.
- A typed answer to a card changes only what it names; settings already made on the card stay.
- A request for code or a prompt no longer opens a skill that would do the work itself, unless you name the skill.
- When you do not allow a skill's script, the chat still writes the complete answer itself.

## 0.8.1 — 2026-12-24

### Added
- **Error reports**: an unexpected error is saved as `logs/crash-<date>.txt` and shown with a **Copy report** button. A sudden close is reported at the next start.
- **Settings > Diagnostics**: ten fixed requests, most of them real ones that VAS once got wrong, run through the real chat model (`tests/golden/cases.json`). Nothing is made or saved.
- **BPM** column in Music, measured from the sound for new and existing tracks.
- `tests/sandbox`: a clean-install test for Windows Sandbox.

### Changed
- **The safety check explains a refusal**: how sure it was, its limit, how many pictures were over it and at which second, with "Try again" and "Change the description". AI Video no
  longer repeats a refused clip silently. New Video marks the scenes whose clip was refused. The check itself is as strict as before.
- A prompt for a Rust server names and describes the game. Requests for ideas get ideas at once instead of a question.

### Fixed
- VAS trusted any Ollama that answered on its port. It now uses only its own and moves to another port when a different program has the usual one.
- Very long chats and research could leave no room for the answer. Older messages and research are shortened first.

## 0.8.0 — 2026-12-24

### Changed
- **Videos never start on their own.** The chat says what it understood, asks for missing details and waits for "Answer & start" or the word "start". Clips made with AI go to
  AI Video, narrated videos to New Video. AI Video and New Video ask first too (can be switched off). The Agent asks once when its plan has a video.
- **A prompt stays a prompt**: asking for one (also برومبت / برومت / برموت) gives a text to copy and makes nothing. "رست" is the game Rust unless programming is mentioned.
- **Chat for everything**: new answer types (AI prompt, text, explain), each with a tip; the answer comes in the language of the message; no longer aimed only at video makers.
- **Sources** are folded away behind a "Sources (n)" button under the answer.
- **Pro Edit**: instructions in your own words; clear lengths (keep everything, as the style, a time) with no hidden one minute limit; the footage's own music runs on without being
  chopped; cuts on the beat; a copied style now carries shot rhythm, light, contrast, colour tone and the change between shots, measured against your footage; "Change settings…" edits
  the same video again without analysing it again; the last 5 versions are kept.
- **Music**: its side chat is gone.

### Added
- **Folders**: see, open and change where videos, edits, AI videos, pictures, music, scripts and projects are saved (Settings, and in the tabs). Files move along.
- **Text on the clip** in AI Video.
- **A README the chat reads** (`app/vas/assets/README.md`): questions about VAS itself are answered from it.

## 0.7.0 — 2026-12-23

### Added
- **Agent** tab: give it a goal, approve its plan, and it uses the right tools (web research, pictures, videos, songs, PowerPoint, Word,
  PDF, Excel, code, skills). Several chats, Stop at any time, results collected in a project. Local models only; a paid model is used only
  when you name it in the message, and still asks first.
- **Projects**: chats, videos, pictures, music and files in one place, with their own instructions and notes.
- **@ mentions**: type @ in a chat to use another chat, video or file; the chat can also add details to another chat.
- **Several chats in every tab**: a chat panel beside New Video, Music, Pro Edit, AI Video, AI Image and Code.
- **AI Image**: pictures from an Arabic or English description, styles, change a picture, enlarge, gallery with search.
- **AI Video**: short clips from a description or a picture (FastWan 2.2 5B, about 24 GB download). A 5 second clip takes about 3 minutes on an
  RTX 5060 Ti. The model fits itself to the free graphics memory; with too little free memory (a game is open) VAS says so and does not start.
  New Video uses AI video only when you choose it.
- **Pro Edit**: automatic editing of raw footage (silences, repeated takes, captions, music, sound) and Copy Style from a reference video.
- **Code**: a coding assistant for a folder: reads, edits with undo, runs commands after you allow them, uses current documentation.
- **New Video > Scenes**: AI video, AI pictures with camera movement, or ready footage.
- **Connections** (Settings): sign in to Canva, Higgsfield, Runway, HeyGen, InVideo, Gamma, Notion and others, or use an API key; search
  the official MCP registry for more. All off until you connect them.
- **Self-Training** (Settings > Memory): teaches a copy of the chat model (about 10 GB) your style from starred answers. It is kept only when it does
  better on answers it has never seen; the original model is not changed.
- **YouTube skills**: 11 skills adapted from youtube-agent-skill (Jake Schincariol, MIT) and extended for Arabic: scripts and scored hooks, titles with
  thumbnail text, videos that beat their own channel in a niche (live), chapters, Shorts, retention, comments, SEO, planning, channel audit, cut lists.
- **11 more skills**, rewritten short for the local model and for Arabic from open-source packs: write-copy, write-ads, social-posts, build-offer,
  write-emails (Corey Haines, MIT), natural-writing (blader/humanizer, MIT), arabic-editor (claude-arabic-writing, MIT), plan-idea and fix-bug
  (obra/superpowers, MIT), review-code (Addy Osmani, MIT), design-page (Anthropic frontend-design, Apache 2.0).
- **Find a skill** (Settings > Skills, or ask the chat): searches the open directory skills.sh and installs a skill after you agree.
- **VAS_Setup.exe** (`output\installer`), a Setup Wizard on first launch, Check and repair, Restore a backup, and a full uninstall.

### Changed
- Backups also hold the settings.
- Excel: the Agent describes inputs, tables and one formula per column; VAS builds the cells, totals and running balances and checks them.
- Code projects use their own Python environment, never the one VAS runs on.

### Fixed
- The chat gave an empty answer when the model called a skill by its own name.
- Stop in the hardware monitor did not answer while VAS was asking for approval; a cancelled request now closes its window.
- Stop and Thermal Guard were not checked while the model was writing a function call; now they are, four times a second.
- If Ollama stops for any reason, VAS starts it again with the next message instead of failing until a restart.
- A hard pause of Thermal Guard now really stops the model in the Agent, New Video, Code and @ mentions; it used to keep writing in the background.
- A model that looped inside a function call could keep the graphics card busy for minutes; each step now has a limit.
- Questions about a linked page or video are answered from its own text, not from unrelated search results.
- A request to analyse or summarise a linked video could open a skill that does not fit, or start a new video.
- After a declined script the chat only said what it would have run; it now answers the request itself.
- The same skill script could be run, and asked for, several times in a row.
- Excel results could point one row too high. The Agent now also checks what every total adds up before it delivers a workbook.
- The online voice service sometimes refuses on a slow connection: VAS waits longer and keeps the lines that are finished.
- Your own footage was skipped in New Video with the look "footage" when no stock video key was set.
- VAS.exe could open itself again and again on a PC where its other parts were not installed yet.
- HTTP MCP servers did not connect.
- A video could stop with an error when Ollama needed some seconds to free the graphics card; VAS now waits.
- An ended sign-in now says to connect again.

## 0.3.4 — 2026-12-23

### Added
- Text size: A−/A+, Ctrl + mouse wheel and Ctrl +/−/0 in the chat; Settings > General > Text size for the chat and for the whole app (80-200%).
- Chat layout: drag the line next to the chat list to resize it; a button switches the chat column between normal, wide and full width.
- New Video > My videos: search titles, ideas and narration; filter by Shorts / long, ready / not finished, and date (today, yesterday,
  7 days, 30 days, a specific day).
- The chat can start a video: ask for one and VAS makes it in the background, with a notice when it is ready or stopped.
- Channel and video idea questions read live YouTube data (real view counts of recent videos and of their channels) and compare topics.
- Hardware monitor: buttons to shrink it to a thin bar or to dock it into the bar at the bottom of VAS (with power, CPU, RAM and Stop all).

### Changed
- "Script Chat" is now "Chat". Models, Memory and Skills moved from the sidebar into Settings.
- The chat no longer searches the web for messages that need no information ("make it shorter", "thanks"), and plans searches with the
  conversation in mind.
- Monitor buttons are named "Stop all" (VAS stays open) and "Close VAS".

### Fixed
- Requests to make a video were treated as programming questions, and the chat sent the user to other services.
- Search results and Web Library items about a different subject are dropped.
- Closing or testing one copy of VAS no longer stops the helper programs of another copy.

## 0.3.3 — 2026-12-23

### Fixed
- Arabic speech: words reported as wrong (ثلاث, بساعة, تساعد, بالفرق) and similar ones. Tashkeel now reads neighbouring
  lines for context, common misreadings are corrected, and the final taa marbuta is no longer swallowed at a pause.
- Script text no longer keeps stray vowel marks written by the model.

## 0.3.2 — 2026-12-23

### Added
- **Arabic tashkeel before speech** (`services\tashkeel.py`, CATT, Apache 2.0, local): voices no longer guess the vowels.
  Rules correct commands (حَافِظْ, not حَافَظَ), pauses and joined words. The script and captions stay plain; a word the user
  diacritizes is spoken as written.

### Changed
- ACE-Step models are installed.

## 0.3.1 — 2026-12-23

### Added
- **Local AI pictures** (`services\pictures.py`): RealVisXL V5 Lightning draws one picture per scene, offline and free.
  Risky places (bathroom, pool, ...) are drawn without people, people are asked for in modest clothes, and a local
  checker reviews every picture; a rejected picture never reaches the video.

### Changed
- Arabic narration is always simple standard Arabic (the local model mixes dialects), with a proofreading step and
  dialect words rewritten. Short videos are written in one go, so the points follow in order.
- Picture descriptions are written in a separate English step.

### Fixed
- Videos no longer fall back to moving colour backgrounds: if pictures are missing for more than a quarter of the
  scenes, VAS stops and says what to do.

## 0.3.0 — 2026-12-23

### Added
- **New Video tab** (`services\video.py`, `ui\pages\new_video.py`): platforms first (YouTube, YouTube Shorts, TikTok,
  Instagram Reels, Facebook; several at once), then idea → script (qwen3 + live web research + memory) → voiceover →
  visuals → captions → edit → upload package. Every step is its own job (Job Runner, Thermal Guard, Stop), can be edited
  before the next one, and is cached: a stopped or edited video redoes only what changed. "Make the whole video" or
  "Step by step". Shorts 15–180 s (default 52 s, 1080x1920); YouTube up to 10 min (default 9 min, 1920x1080).
- **Voices** (`services\voices.py`): every edge-tts voice from the live list, picker with language / gender / search
  filters, Preview, default voice per language; Piper voices for Offline (Models tab), chosen automatically when Offline.
- **Visuals** (`services\stock.py`): own footage folder, Pexels and Pixabay (your free keys, kept in Windows Credential
  Manager), Wikimedia Commons photos without a key; replace any clip by search, own file or an MCP tool. `credits.txt`
  lists source, author, licence and page of every clip; required credits also go into the description.
- **Music tab** (`services\music.py`): import, YouTube link, YouTube search with the official player inside VAS, button for
  the YouTube Audio Library (new files in Downloads are offered for import), local AI songs with ACE-Step 1.5
  (`services\ace_music.py`). Mood per track and automatic choice. Licence problems are shown as warnings, never a refusal,
  including YouTube's rule that Shorts over one minute with a Content ID claim are blocked.
- **Captions** (`services\captions.py`): faster-whisper word times aligned to the script, four animated styles, Arabic RTL.
- **Edit**: FFmpeg with NVENC, slow zoom on photos, music looped or trimmed and ducked under the voice, -14 LUFS.
- **Upload package** (`services\publish.py`): one folder per platform with `video.mp4`, `thumbnail.jpg`,
  `upload-info.txt`, `credits.txt`; platform limits enforced; Copy buttons, preview, Open folder. VAS never uploads.
- "Improve with an expert": optional, uses an enabled provider and asks before every paid call.
- Settings > Video & Music; Data Usage category "Video & music"; `videos.db` in the daily backup.
- Dev checks: `app\dev\test_video.py` (stock, voices, mix, ar, en), `app\dev\test_video_ui.py`.

### Known limits
- ACE-Step songs: the program is installed, but its models (about 10 GB) are not downloaded and no song was generated yet.
- Without a Pexels or Pixabay key only photos are found; Wikimedia Commons is sometimes too busy and often off-topic.
- Traffic of the in-app YouTube player is not counted in Data Usage.

### Changed
- After a skill is loaded, the model is reminded of the user's request (it sometimes forgot it), and a skill script
  never runs (or asks for approval) before the skill's instructions were read.

### Fixed
- If the online voice service stops midway, the finished lines are kept and a clear message is shown.
- Selecting a table row from code did nothing in the right-to-left layout.
- `net.request` failed on redirected requests.

## 0.2.0 — 2026-12-22

### Added
- **VAS.exe** (`VAS.exe` + `runtime\` in VAS_HOME, PyInstaller 6.22.3 onedir, `build\VAS.spec`,
  `build\build_exe.py`). VAS_HOME = the folder of VAS.exe. PyTorch is not bundled: the stress test runs its GPU load
  in a child process of `.venv` (still gated by Thermal Guard before every batch). `VAS.exe --selftest [--chat]`
  checks every bundled library (and optionally a full chat with a skill) and writes `logs\selftest.txt`.
- **Skill Loader** (`services\skills.py`): Agent Skills (folders with `SKILL.md`) from
  `%USERPROFILE%\.claude\skills` (shared with Claude Code) and VAS-only folders (setting `skill_folders`, default
  `<VAS_HOME>\skills`). YAML frontmatter (`name`, `description`, `disable-model-invocation`), hot reload without
  restart, enable/disable per skill, a system-prompt index of one line per enabled skill (< 1500 tokens).
  - Tools for the model (Ollama tool calling): `load_skill`, `read_skill_file` (confined to the skill folder),
    `run_skill_script` (only the skill's own scripts; approval dialog every time, default button Deny; timeout; runs
    in the GPU lane: suspended while Thermal Guard pauses, killed by Stop). Max 2 skills loaded at once.
  - Wrong script arguments return the script's `--help` to the model; calls made in the same breath as `load_skill`
    are held back until the instructions are read; an empty answer caused by an unparsable tool call is retried once.
  - Import from a zip or a GitHub URL (also `/tree/<branch>/<path>`), into the VAS folder or the shared folder.
    Repositories without `SKILL.md` (e.g. a collection of DESIGN.md files) get a generated `SKILL.md` index.
  - "Export for Claude.ai": a zip with `<name>/SKILL.md` at the top, frontmatter fixed to the published rules (name
    a–z 0–9 -, ≤ 64, no reserved words; description ≤ 1024, no XML tags); dev-only folders (tests, demos, site…) left out.
- **Skills tab** (EN/AR, RTL): skills list (on/off, folder, description, instructions preview), Import zip, Import from
  GitHub, Open folder, Export for Claude.ai, Remove (VAS folder only), Folders; sub-tabs MCP servers, Expert models
  (paid), External calls.
- **Providers** (`services\providers.py`, `config\providers.json`): every provider off by default.
  - MCP client (official `mcp` SDK 2.4.0): stdio and streamable HTTP servers; secrets in Windows Credential Manager
    (keyring); tool definitions compacted to a 14 000-character budget so large servers fit the 12k context.
  - `ask_expert` tool for the Anthropic Messages API or any OpenAI-compatible endpoint: blocked unless enabled, Online,
    under the provider's daily spend limit **and** approved by you in a dialog for every single call.
  - Every external call (ok / blocked / denied / failed, cost, bytes) is logged in `data\usage.db`
    (`external_calls`) and shown under Skills › External calls; Data Usage has new categories Skills and Providers.
- The answer footer shows the skill / MCP tool / expert used; live status "Loading skill…", "Running …",
  "Waiting for your approval…".
- Portable **FFmpeg 9.1** (`tools\ffmpeg`) on the PATH of VAS child processes; npm cache redirected to `cache\npm`.
- Installed skills: `ffmpeg-skill`, `awesome-design-md` (generated index), `ctx-doctor`, `ctx-stats`, `ctx-upgrade`
  (context-mode; manual-only).
- Dev checks: `app\dev\test_skills.py` (hot reload, ffmpeg cut + burned subtitles, export, MCP, ask_expert, speed),
  `app\dev\test_approval_ui.py`.

### Changed
- Chat engine: tool-calling loop (up to 12 rounds) with zero overhead when no skill or provider is enabled.
- Version 0.2.0.

### Fixed
- Dev screenshot/approval scripts no longer save the forced UI language to `config\settings.json`
  (this is what had switched the UI to Arabic); Qt 6 `quit()` in the screenshot script.

## 0.1.1 — 2026-12-17

### Added
- **Hardware monitor widget** (`app\vas\ui\hw_widget.py`): always-on-top floating widget, shown while VAS runs.
  - Live every 2 s: GPU name, temperature (green < 70 °C, yellow 70–74 °C, red ≥ 75 °C), load, VRAM, power draw,
    Thermal Guard state; CPU load, live clock, temperature "N/A"; RAM; current job; active model.
  - **Stop**: cancels every job (generation, downloads, updates), unloads all models, shows "Stopped — VRAM freed".
  - **Quit**: closes VAS completely (its Ollama, model runners and anything running from `tools\`); asks only if a job is running.
  - **✕** hides only; remembered across launches; one-time tip. Reappears automatically on a Thermal Guard pause.
  - Compact (one line) / expanded (click the header), draggable, remembers position and size, opacity setting
    (default 90 %), kept inside the visible screen area, double-click opens VAS, English/Arabic (RTL).
- **Tray icon** (`app\vas\ui\tray.py`): live GPU temperature in the tooltip; menu Open VAS, Show/Hide widget, Stop, Quit.
- Settings: "Show widget", "Show widget on startup" (ON), "Widget opacity".
- `Services.stop_all()`, `Services.activity()`, `JobRunner.cancel_all()` / `running()`; `services\procs.py`
  (stops VAS child processes on Quit); `services\cpu_stats.py` (CPU load / clock / RAM for the shared monitor).
- Chat answers cap their length and stop a model that starts repeating itself in a loop.
- Logs older than 14 days are deleted automatically at startup.
- Dev checks: `app\dev\test_widget.py`, `app\dev\test_search20.py`.

### Changed
- **Web search** (`services\web_search.py`): ddgs engines in rotation (Yahoo, Yandex, Brave, DuckDuckGo, Mojeek,
  Startpage), random 0.6–1.6 s delay between engine requests, rate-limit errors (HTTP 429/403/202/5xx, network
  errors, 3 empty answers in a row) tracked per engine with a 15-minute backoff, Wikipedia (EN/AR) only as the
  last fallback. Brave redirect links are resolved to the real URLs. The answer footer shows the engine used.
- **Research** (`services\research.py`): max 2 queries per message (1 for short/simple messages); the Web Library is
  checked first and a relevant result from the last 24 h means only 1 fresh query; exactly the top 3 pages are read
  (the next result replaces a page that cannot be read; social/video sites and bare homepages are tried last,
  search-engine pages are skipped; a live re-read of a URL replaces its Web Library copy). The "pages to read" setting
  was removed.
- Answers cite their sources inline as [1], [2]… more reliably (a short reminder is added next to the question).
- Bing and Google are not used: in testing Google answered 403 and Bing returned empty or unrelated results.
- Thermal Guard is the single shared hardware monitor (status bar, widget, tray); CPU temperature is no longer read.
- CPU temperature shows "N/A" with the tooltip "Requires admin access — not used by VAS"; CPU thresholds are hidden.
- Closing the main window quits VAS (same path as Quit).

### Removed
| Item | Size freed |
|---|---|
| Ollama models `qwen2.5-coder:14b`, `qwen2.5-coder:7b` (deleted with the VAS Ollama; none in the system Ollama or `%USERPROFILE%\.ollama\models`) | 12.74 GiB (13.68 GB) |
| `cache\uv\` (uv download/build cache) | 4.88 GiB (5.24 GB) |
| Leftover test homes `cache\vas_test2_*` (6) and `cache\vas_e2e_*` (4) | 15.8 MB |
| `cache\icon_sheet.png`, `cache\run_err.txt` | 57 KB |
| `app\dev\ui_e2e.py` (broken: drove the removed Web Search toggle) | 3 KB |
| `app\dev\install_tools.py` (superseded by Models tab → Install Ollama / Phase 7 Setup Wizard) | 1 KB |
| `app\dev\i18n_update2.py`, `app\dev\i18n_update3.py` (one-time string migrations, already applied) | 27 KB |
| `__pycache__` folders (regenerated automatically) | < 1 MB |
| `app\vas\services\cpu_temp.py` (LibreHardwareMonitor reader) | 2 KB |
| Python packages `wmi` 1.5.1, `pygments` 2.21.0 | 4.7 MB |
| Dead code: `link_reader.now_iso`, `ModelManager.unload_all_heavy`, `ModelManager.check_updates_async`, `OllamaService.owns_server`, `theme.arabic_font_family`, `Services.connectivity` alias, setting `ollama_exe`, 24 unused imports, a stray UTF-8 BOM in `jobs.py` | — |
| i18n keys for the CPU sensor, CPU thresholds and "pages to read" (6 keys) | — |

Test scripts now remove their temporary VAS_HOME folders (on exit and at the start of the next run). No logs were older than 14 days.

### Fixed
- The Phase 1 Thermal Guard test could pass or fail by timing: it simulated 76 °C while the live poll read the real GPU. The simulation now feeds the live poll too.

## 0.1.0 — 2026-12-17
- Phase 1 and the Phase 1 update: core app, Script Chat, Memory/Learning, Models, Settings, Thermal Guard,
  portable Ollama, connection modes, always-fresh research, Web Library, Link Reader, Reference Video service,
  model updates, Data Usage, ComfyUI Desktop detection, logo-based theme, installer spec.
