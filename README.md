# midgar ai prompt

the exact prompt we gave 4 ai coding models to build midgar from final fantasy vii (the steel plate on its pillars with eight glowing mako reactors around the rim, the sector 7 slums under the plate with the central pillar and the 7th heaven bar, the train line, the sector 5 church with its flower patch, wall market, and the shinra building in the centre) as a stylized voxel scene that builds itself.

![one frame from the four-model midgar compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 6 10 15 20 25 29.9
```

that drops stills into `shots/` at those seconds.

to record your own 30s strip the same way we did (needs ffmpeg):

```bash
python tools/record_strip.py . strip.mp4 900
```

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the scene's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 30 seconds (900 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads). time is wall clock from start to finish. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models, all started at the same time on dec 7, 2026 (7:47 am america/new_york). top to bottom:

| strip | model | lab | cli | time | price |
|---|---|---|---|---|---|
| 1 | nemotron-3-5-super-high | nvidia | devin | 4m 05s | $0.25 |
| 2 | gemini-4-neon-high | google | agy | 17m 14s | $2.71 |
| 3 | grok-4-7-high | xai | devin | 12m 50s | $5.98 |
| 4 | gpt-6-2-astra-high | openai | devin | 24m 22s | $4.59 |

prices are api-equivalent from each run's token log × each lab's published list rates (per 1M tokens: nemotron 3.5 super $0.20 in / $0.04 cached / $0.50 out; gemini 4 neon $3 / $0.15 / $15; grok 4.7 $2 / $0.50 / $6 (no request went over 200K tokens); gpt-6.2 astra $8 / $0.40 / $40). they are not a share of a monthly plan. most of every price is cache reads from the model re-reading its own file between screenshot checks.

every model finished on its first try. those are their real, unedited recordings.

## what's in this repo

- `PROMPT.md` — the prompt, unchanged
- `shot.py` — the checker the prompt tells the model to run
- `tools/record_strip.py` — the frame-by-frame recorder we used for each strip
- `assets/preview.jpg` — one frame from the compare

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your scene.
