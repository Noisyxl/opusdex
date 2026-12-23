# opusdex

Claude in one small terminal. An unofficial index of models, prices, games, films, commands, prompts and repos.

![The start screen of opusdex](preview.jpg)

Type `/games` or `blender` in the line at the bottom and press Enter. Press `/` from anywhere to start typing.

## Tabs

| Tab | What is there |
| --- | --- |
| opus 5.6, sonnet 5.6, opus 5.5 | Prices, benchmarks, what each model is good for |
| compare | Charts and a calculator for what a task costs |
| games, films, 3d | 21 clips with a player |
| claude code | Install lines, 24 commands, six key words |
| prompts | 10 prompts to copy |
| repos | 61 open source projects with filters |

Model facts were checked on 22 December 2026. Prices and scores change, so follow the source links on each tab.

## Run it

There is nothing to install or build.

```bash
git clone https://github.com/Noisyxl/opusdex.git
cd opusdex
python3 -m http.server 8000
```

Then open http://localhost:8000. Use a server rather than opening the file directly, because browsers can block the start screen's video effect from a local file.

## Put it online with GitHub Pages

In the repo, open Settings, then Pages. Choose "Deploy from a branch", pick `main` and `/ (root)`, and save.

## Files

- `index.html`: the whole site, with its styles, text and code
- `v/`: the clips. `reel.mp4` plays on the start screen
- `p/`: still pictures for each clip

## Credits

This is a fan project, not made by Anthropic. The clips belong to the people who made them. Where the original post is known, the clip links to it. Nobody checked which tools each maker used.
