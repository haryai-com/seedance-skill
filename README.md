# Seedance 2.5 skill for Claude Code and Codex

[中文](README.zh-CN.md)

A skill that lets Claude Code or Codex make videos with Seedance 2.5, ByteDance's video model. Ask for a clip in plain words; the agent writes the prompt, submits the task, waits and saves the mp4. It runs through [HaryAI](https://haryai.com/en/seedance-2-5?utm_source=github&utm_medium=readme&utm_campaign=seedance-skill), where Seedance 2.5 costs 12% less than BytePlus's official price and needs no BytePlus account.

What it can do: text to video, a first frame and a last frame, reference images that keep a character or a product, generated sound, and spoken lines with lip sync. Draft mode: see the shots at 480p, then get the same video in 1080p. Seedance 2.0 mini to try an idea for cents.

## Install

Claude Code:

```sh
git clone https://github.com/haryai-com/seedance-skill /tmp/seedance-skill
cp -r /tmp/seedance-skill/skills/seedance ~/.claude/skills/
```

Codex: the same, into `~/.codex/skills/`.

Gemini CLI (asks for your key on install) or Antigravity:

```sh
gemini extensions install https://github.com/haryai-com/seedance-skill
agy plugin install https://github.com/haryai-com/seedance-skill
```

Other agents that load skills (Cursor, OpenCode, Hermes Agent, OpenClaw and others): copy `skills/seedance` into the folder they read skills from; many read `~/.agents/skills/`.

Then give it your key, from your [HaryAI account page](https://haryai.com/en/dashboard?utm_source=github&utm_medium=readme&utm_campaign=seedance-skill). Desktop apps don't read `export` lines in your shell profile, so keep it where your agent keeps its settings, as `HARYAI_KEY` (Codex: `[shell_environment_policy.set]` in `~/.codex/config.toml`; Claude Code: `env` in `~/.claude/settings.json`), or save the key alone in a text file at `~/.haryai/key` (on Windows `%USERPROFILE%\.haryai\key`, with no `.txt` at the end).

Node 18 or later. No other dependencies.

Want images too, or the cheapest model picked for each job? The [HaryAI plugin](https://github.com/haryai-com/plugins) for Claude Code and Codex does both; this skill is the video-only one.

## Use

Ask the agent, for example: "Make a 5 second vertical clip of a cat chasing a laser pointer, with sound." It shows the model, length and estimated price and waits for your yes before submitting (a confirmation card in Claude Code), then saves the file to `./out`.

When the look matters, a person or a product, it first makes the opening frame as a still with Nano Banana 2.1 (about $0.0168 an image) and asks you to approve it, so you don't pay for a clip to find out the face is wrong. For a 1080p video it offers a draft first: the shots at 480p and the 480p price, then the 1080p final of that same draft once you like it. Several clips can continue one another: each starts from the previous clip's last frame (needs ffmpeg).

The script also works on its own:

```sh
node ~/.claude/skills/seedance/scripts/seedance.mjs "A paper boat sailing down a rain gutter, close up" --duration 5 --ratio 9:16
node ~/.claude/skills/seedance/scripts/seedance.mjs "She turns and smiles" --first frame.jpg --flash --resolution 480p
node ~/.claude/skills/seedance/scripts/seedance.mjs "Two people argue in a kitchen at night" --ref him.jpg --ref her.jpg --audio --draft --duration 10   # a 480p draft
node ~/.claude/skills/seedance/scripts/seedance.mjs --final <draft id>    # its 1080p final
node ~/.claude/skills/seedance/scripts/seedance.mjs "A storyboard to try" --mini --resolution 480p   # the cheapest try
node ~/.claude/skills/seedance/scripts/seedance.mjs --task <id>    # resume
node ~/.claude/skills/seedance/scripts/seedance.mjs "She turns and smiles" --first frame.jpg --estimate   # price only, nothing submitted
node ~/.claude/skills/seedance/scripts/keyframe.mjs "A woman in a yellow raincoat on a city street, 9:16" --ratio 9:16   # a still for the first frame
```

## Cost

Paid from your HaryAI balance per second of video. Seedance 2.5 at 720p is $0.203 a second; Seedance 2.5 Flash at 480p is $0.059; Seedance 2.0 mini at 480p is $0.012. A draft costs the 480p price ($0.09 a second) and its final the 1080p price ($0.5). A failed or moderated task is refunded. Using the skill in Claude Code still runs on your own Claude plan; only the video is paid from HaryAI. All prices: [Seedance API pricing](https://haryai.com/en/seedance-api-pricing?utm_source=github&utm_medium=readme&utm_campaign=seedance-skill).

## Related

- [seedance-2.5-api](https://github.com/haryai-com/seedance-2.5-api): the API itself, curl examples, Q&A
- [seedance-comfyui](https://github.com/haryai-com/seedance-comfyui): the same in ComfyUI (in ComfyUI Manager)
- [n8n-nodes-haryai](https://github.com/haryai-com/n8n-nodes-haryai): the same in n8n (npm `n8n-nodes-haryai`)
- [deepseek-codex-claude-code](https://github.com/haryai-com/deepseek-codex-claude-code): DeepSeek V4 in Codex and Claude Code
- [nano-banana-api](https://github.com/haryai-com/nano-banana-api): Nano Banana 2.1 and 2 through the OpenAI images API or Gemini's own format
- API reference: [docs/video.md](https://haryai.com/docs/video.md)

MIT. Prices as of 2026-12-09.
