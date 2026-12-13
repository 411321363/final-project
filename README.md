# Room Layout

A web app for planning a room: enter the room and your furniture, let the app (or an AI model you choose) arrange it by interior-design rules, and turn the result into a realistic picture with an image model.

Interface in **English, 繁體中文 and Монгол**. Installable as an app on phone or computer (PWA). No server and no build step: it is plain HTML, CSS and JavaScript.

## What it does

1. **Room**: size, ceiling, doors, windows, floor (planks, tiles, tatami…), walls (paint, brick, wood…) and an accent wall.
2. **Furniture**: type, real size and an optional photo for each piece.
3. **Arrange**
   - *Auto-arrange*: a built-in search places everything by design rules and explains each choice.
   - *Arrange with AI*: a **member** model proposes a layout, the rule checker scores it, and an optional **leader** model reviews it and sends it back for fixes. Every round is logged (errors, warnings, time) and can be copied or downloaded as CSV.
   - The rule checker flags overlaps, blocked doors, missing walkways, beds without access, a sofa not facing the TV, tall furniture in front of windows, and more. Problem pieces are outlined in red on the plan.
4. **Photo**: an eye-level camera view of the room. Send it with your furniture photos to an image model (hybrid), or send only the photos and a text description (no reference), and get a realistic picture back.
5. **Score**: tick what each generated picture got right; results go into a table you can copy or download as CSV. A fix-up prompt is built from your ticks and can be sent back to the image model.

## AI models

Open **AI models** in the header.

| Role | Providers |
| --- | --- |
| Layout member and leader | Claude (Anthropic), Gemini (Google), OpenAI |
| Image model | Gemini (Nano Banana models), OpenAI (GPT Image models) |

- Paste the API key for each provider you want to use:
  - Claude: [Anthropic Console](https://console.anthropic.com/)
  - Gemini: [Google AI Studio](https://aistudio.google.com/apikey)
  - OpenAI: [OpenAI platform](https://platform.openai.com/api-keys)
- Press **Load my models** to fill the model lists with the models your key can use. You can also type any model ID.
- The preset model IDs were current in December 2026. Model names change often, so use **Load my models** if a preset stops working.

### Keys and privacy

- The app calls the providers **directly from your browser**. Keys are stored only in your browser (for the session, or on the device if you tick *Remember keys on this device*).
- Keys are **never** in the code, so they are never uploaded to GitHub. Do not paste a key into any file in this repository.
- Every call is billed to your own key.
- Furniture photos and the camera picture are sent to the image provider you choose. Use your own photos and leave people out of them.

### Technical notes

- Claude: Messages API with the `anthropic-dangerous-direct-browser-access` header, which allows browser calls.
- Gemini: `models.generateContent` (text, and image output with `responseModalities: ["TEXT","IMAGE"]`).
- OpenAI: Chat Completions for text; Images `edits` (up to 16 reference pictures) or `generations` for pictures.
- If a provider changes its browser (CORS) policy or retires an endpoint, the app shows the provider's error message.

## Put it on GitHub Pages

**On the GitHub website (no Git needed)**

1. Create a new repository on GitHub, for example `room-layout`. Make it public (GitHub Pages on a free account needs a public repository).
2. Unzip `room-layout-app.zip` on your computer.
3. In the new repository, click **Add file → Upload files**, then drag in **everything inside** the unzipped folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.nojekyll` and the `icons` folder. (Do not upload the zip itself; GitHub does not unzip it.) Click **Commit changes**.
   - `.nojekyll` is a hidden file. If your file browser hides it, it is optional; the app works without it.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and click **Save**.
5. After a minute or two the app is live at `https://YOUR-USERNAME.github.io/room-layout/`.

**With Git**

```bash
cd room-layout-app
git init
git add .
git commit -m "Room Layout app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/room-layout.git
git push -u origin main
```

Then turn on GitHub Pages as in step 4.

## Run it on your own computer

Open `index.html` in a browser. Everything works except installing and offline use, which need a web server:

```bash
cd room-layout-app
python -m http.server 8000
# open http://localhost:8000
```

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Service worker: keeps the app usable offline (AI calls still need the internet) |
| `icons/` | App icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Limits

- Rectangular rooms only; furniture is treated as rectangles.
- The design rules are common interior-design guidelines turned into numbers, not an official standard.
- An item's front is worked out from the wall it is closest to, so a sofa standing in the middle of a large room can be read as facing the wrong way.
- Image models may still move, add or change furniture; the score sheet is there to measure that.
