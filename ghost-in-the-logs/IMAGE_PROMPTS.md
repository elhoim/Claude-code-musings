# GHOST IN THE LOGS: image prompts

Each image has its own prompt file in `prompts/`; see `prompts/README.md` for the table.
Every file is self-contained (style anchor, character description and negative prompt are all inside).

## Order
1. `01`-`03`: reference images for Rin, SIGMA and the Ghost. Generate these first and attach each as a reference for the later shots of that character.
2. `04`-`13`: character shots (flat light-grey background so I can cut them out locally).
3. `14`-`20`: backgrounds (16:9, at least 1920x1080, no characters).
4. `21`-`23`: optional extras.

## Rules
- One image per prompt, no text inside the image (type and HUD are added in code).
- Save each result to `assets/images/` under the name on the first line of its prompt file, then tell me.
- B2 and X3 should be generated with B1 and B6 attached as references so the camera and layout match.
