# Make a narrated video from an idea — narrated by 藤村p from the start

The finished deliverable is one editable Videosly project. VideoExpress supplies a silent clip for each segment through its connection to Videosly. The narration is recorded from the start in the user's existing CloneVoice clone **藤村p**, set directly at generation time with its known clone ID. Videosly times the clips to the narration, adds captions and handles subsequent edits. **No MP3 is uploaded and no voice clone is created anywhere in this workflow.**

**What this fork changes.** Two rules differ from the upstream playbook, and this file and SYSTEM_PROMPT.md govern wherever the bundled references still describe the old flow: (1) **Voice** — never upload an MP3 and never create a clone; generation uses the existing clone 藤村p directly via its known ID `clonevoice:415639` (recovered from a finished project's data on 2026-12-06, see section 2), and the Videosly editor picker is kept only as a fallback. (2) **Visual style** — every clip uses one fixed style: ベクター線で描かれたシュールでコミカルなフラッシュアニメ風2Dカートゥーン（ミニマル・デフォルメ）— flat vector-line 2D cartoon, surreal and comical Flash-animation style, minimal deformed proportions.

**Verification status.** The VideoExpress generation controls were recorded in a signed-in editor. A full run on 2026-12-06 confirmed the whole route end to end: VideoExpress clips matched through `videosly_find_media`, one `videosly_generate_video` with a provisional built-in voice, the CloneVoice picker in the Videosly editor applying the named clone to all scenes, a narration trim through `videosly_edit_video`, and a final render. The CloneVoice web UI displays **no numeric clone ID** and `videosly_find_options` does **not** list clones — but a second run on 2026-12-06 recovered the ID from the finished project's own data: `videosly_player_data` records `voiceId: "clonevoice:415639"` on every voiceover asset of 『ノアの方舟伝説』, so generation now sets 藤村p directly and the picker route remains only as a fallback. Check the live tool schema before a write and the visible control before a browser action.

## 1. Start with the user's idea

Use the supplied idea. No MP3 or voice file is an input to this workflow, and nothing is uploaded to CloneVoice. If the user names a different existing My Voices clone, use that name in place of 藤村p everywhere below (for a different clone, whose ID is not known, use the editor-picker fallback in section 2). Ask for the idea only if it is missing. Honor any supplied duration, aspect ratio, script, language, caption or music choice. Defaults are about 30 seconds, 9:16, readable captions and no music. Landscape 16:9 is supported by the observed clip editor. VideoExpress offers only 9:16 and 16:9, so square is not available in this workflow.

Check that the current chat can control a browser and call the Videosly tools. Run `videosly_get_guide {}` and `videosly_get_usage {}`. Check MCP access and the requested duration against the current allowance. Confirm that create and edit tools are available. If access has expired, the user reauthorizes privately. A browser-only session cannot run this recipe as written.

## 2. Voice plan: 藤村p from the start, never uploaded

Do not open a clone-creation form and do not upload anything. The narrator is the user's existing CloneVoice clone named **藤村p** (Japanese; shown as 藤村P in the editor picker), already finished in My Voices. Its clone ID is **415639**, recovered on 2026-12-06 from the finished project 『ノアの方舟伝説』: `videosly_player_data` records `voiceId: "clonevoice:415639"` on its voiceover assets. The CloneVoice web UI and `videosly_find_options` still expose no ID — do not look for it there, and never guess a different one. The route is:

1. Generate once with `look.voice: "clonevoice:415639"` (section 5). No provisional narrator and no editor revoicing in the normal route.
2. After generation, verify on the same `videoId` with `videosly_player_data` that the voiceover assets carry `voiceId: "clonevoice:415639"`, and check the project with `videosly_get_video` / `videosly_open_video` before delivery.
3. Fallback only: if generation with that voice fails, or verification shows a different voice, apply 藤村p in the Videosly editor for that same project: **Layers → Voiceover Narration → Change → CloneVoice tab → search 藤村p → select 藤村P → All scenes → Save**. Reload the editor and confirm the speaker label still shows 藤村P, then re-verify through MCP.

If 藤村p cannot be applied by either route, stop and report. Never substitute a similar-sounding name. The user handles passwords, verification codes, API keys, consent boxes, Terms and connection grants. Hand over before opening a screen likely to expose a secret. Resume on a nonsensitive view after the user returns control. Leave user management, transactions, billing, purchases and upgrades with the human.

## 3. Write the script in shots and get approval

Break the idea into short spoken segments. Give each a visual action and a target length between 3 and 10 seconds. Start with the guide's rough estimate of 2.9 words per second, leaving room for natural pauses. Decide where each shot starts and ends. Four targets of 7, 8, 8 and 7 seconds work for a 30-second plan. Show the exact narration in order with those times and wait for approval. If the user revises a line, show the updated wording before generation. [Writing shot prompts](docs/video-prompting.md) · [Four-shot worked example](examples/cold-glass.md)

## 4. Make the silent clips in VideoExpress

Use browser automation at app.videoexpress.ai. In **Create with AI → Create Video From Prompt**, make one clip for each approved segment. Start the image and motion prompts with the same unique project, segment and take tag. Set the correct ratio and turn public gallery sharing off before creating either an image or a video.

**Fixed style (mandatory).** Every image prompt and every motion prompt must carry the house style line verbatim: `flat vector-line 2D cartoon, surreal and comical Flash-animation style, minimal deformed chibi-like proportions, no text, no letters, no watermark`. Do not mix in other styles (no photorealism, no 3D render, no watercolor) anywhere in the video.

Generate and select the start image. Turn **Advanced Mode** and **Video Only (No Sound)** on. Leave lip sync and narration off. Turn prompt enhancement off and recheck it right before creating. Enable **Manual Video Length, sec**, set the target, recheck it, then submit. Preview the result in **My AI Videos**. Record the chosen take and any displayed ID. Make a replacement only for a failed shot and give it a new take tag. [VideoExpress controls and checks](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videoexpress-browser-flow.md)

## 5. Bring the clips together in one Videosly project

1. Call `videosly_find_media {"source":"videoexpress"}`. The connection exposes finished clips as `ve:<id>`. Match every accepted take by its unique tag and preview. Keep an ordered segment-to-ID map. Check sync or the integration if a clip is missing. If Videosly reports the connection is absent, automate the nonsecret part at app.videosly.ai, hand over for authorization, then repeat this MCP lookup. [Connection handoff](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md)
2. Choose a caption preset using `videosly_find_options`. If music is requested, look up a suitable track and set it low enough for narration. For no music use the connector's `none` option.
3. Submit one `videosly_generate_video` request with a unique `idempotencyKey`, the ratio, and `composition.segments` in approved order. For each segment use its approved `narration`, a `passage` number and `images: [{"media":"ve:<matched id>"}]`. Set `look.voice` to **`"clonevoice:415639"`** （藤村p, see section 2), and include the selected captions and music. `title` and `description` are top-level arguments, not part of `composition`. Retain the returned `videoId`. The segments are the shots of one project. [MCP fields and examples](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-mcp-flow.md)
4. When the draft is ready, verify through MCP on the same `videoId` that the voiceover assets carry `voiceId: "clonevoice:415639"` (use `videosly_player_data`). If they do not, use the editor-picker fallback in section 2; if that also fails, leave the draft pending and report.
5. Poll `videosly_get_video` after the supplied `pollAfterSec`. On failure, read the reason and check for missing pictures. If a request timed out, reconcile its status before retrying. Use the same key for an identical generation retry.

## 6. Review, edit and deliver

Open the ready project with `videosly_open_video`. Match the scenes to the clip map and check the requested aspect ratio and actual duration. Listen for 藤村p across every segment, clear narration, clean cuts and caption timing. Check that the opening and last words are audible. Captions produced from the clone's audio can differ from the approved text. [Videosly caption behavior](https://videosly.ai/knowledge-base/troubleshooting/)

Apply fixes through `videosly_edit_video` on the same project. Use actual scene IDs and the current operation definitions. A `rewrite_voiceover` re-records in the project's current voice, so narration edits keep 藤村p. If a specific edit has no MCP operation, use the Videosly browser for just that change, save, then reopen the same project through MCP. Keep corrected wording subject to narration approval. If the agent cannot hear playback, disclose the listening check still needed.

Return the real player or returned link, the project ID, the applied clone （藤村p) and actual duration if available. Identify any outstanding checks or blockers. An MP4 render may start by itself once a video is ready, but after an edit the mp4 stays the old one until `videosly_render_video` is called. On an MP4 request, call it once and monitor `mp4Status` with `videosly_get_video`. Return the issued download link after completion. The workflow ends at delivery. [Troubleshooting](docs/troubleshooting.md)
