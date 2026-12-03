bg-be-gone has three pages, one per job. **Single** cuts the background out of one image, **Batch** does a whole folder, and **Segment** splits a picture into objects so you keep only the ones you want.

They all start the same way: open an image, let the model think, save what you like.

### On this page

1. [Opening an image](#opening-an-image): the four ways in.
2. [Single: one image](#single-one-image)
3. [Batch: a whole folder](#batch-a-whole-folder)
4. [Segment: pick objects](#segment-pick-objects)
5. [Canceling, and when things go wrong](#canceling-and-when-things-go-wrong)

Every shortcut, with a picture of the moment it helps, is on [Hotkeys](Hotkeys).

---

## Opening an image

Any of these works:

- **The folder button** at the top left.
- **Drop a file** anywhere on the window.
- **Ctrl+O.**
- **Ctrl+V** pastes an image, or an image file you copied in your file manager.

You can also open an image straight from your file manager with *Open with → bg-be-gone*.

An image stays on the page it was opened on. Batch has no room for a single image, so one dropped there opens on Single; drop a folder on Batch instead.

bg-be-gone reads PNG (animated too), JPEG, WebP (animated too), GIF, AVIF, HEIC, TIFF and BMP.

[↑ On this page](#on-this-page)

---

## Single: one image

<p align="center">
  <img src="images/using-single.png" alt="The Single page: a drawing on the left, and on the right the same drawing with its background removed. Art by froggercube (Bluesky)." width="900">
  <br><sub>Single, after <b>Generate</b>: the source on the left, the cut-out on the right, on a checkerboard where it's transparent.</sub>
</p>

### The short version

1. **Open an image.** Stills, animated GIFs and animated WebPs all open the same way.
2. **Pick a Subject** in the sidebar, or leave it on *General*.
3. **Click Generate** (or press Ctrl+Return).
4. **Click Save result…** You get PNG or WebP, which keep the transparency, or JPEG once the background is flattened.

### The details

- **Subject** picks the model by what's in the picture:

  | Subject | Model | Good for |
  | --- | --- | --- |
  | General (objects, scenes) | BiRefNet General | Almost everything. The default. |
  | Person / portrait | BiRefNet Portrait | People, hair. |
  | Anime / illustration | [ToonOut](https://huggingface.co/joelseytre/toonout) (MIT) with PyTorch, IS-Net Anime without | Anime and other drawings. |
  | Fast (lower quality) | U²-Net | Old or slow machines. |
  | Custom model… | any you pick | Shows a **Model** row with the whole list. |

  The row's subtitle names the model, its download size and the video memory it needs, so nothing surprises you.

  ToonOut is BiRefNet fine-tuned on anime. It keeps white and light fills solid, where IS-Net Anime can leave holes. Art drawn over a photo or a screenshot can keep chunks of that background; *General* handles those better.

  ToonOut runs only on PyTorch, so without it (see **Advanced** below) IS-Net Anime runs, and the row's tooltip says *ToonOut needs PyTorch*.

- **Edges**, in Result's header, sets the [Edge quality](Edge-quality): **Off**, **Soft**, **Refined** or **Finest**. The higher levels work the edge again for hair and fur. Changing it redoes only the edges, without running the model again.
- **Compare**, beside Edges, shows the model's own edges while you hold it, or the **\\** key. It's there after a Refined or Finest result.
- **The background** is the button in Result's header (it says *Transparent* at first). Pick transparent, a blur of the original, white, black, green screen, or a color of your own. Blur has a strength that looks the same on any photo size.
- **Animations:** every frame is cut out, and the result saves in the source's format. GIF only knows "see-through" and "not", so a transparent GIF gets hard edges. Animated WebP keeps the soft ones.
- **The two panels** each have their own view. Scroll zooms, drag pans, double-click flips between *fit* and 100%. The header buttons, or a right-click, rotate and flip.
- **Advanced**, when it's there, picks the engine that runs the model (PyTorch or ONNX Runtime), and full precision instead of the default half. [GPU support](GPU-support) explains when you'd want either.

> [!TIP]
> The footer names the device that actually ran the model, like *AMD (ROCm)* or *CPU*. If you were hoping for your GPU and see *CPU*, [GPU support](GPU-support) is the page for you.

[↑ On this page](#on-this-page)

---

## Batch: a whole folder

<p align="center">
  <img src="images/using-batch.png" alt="The Batch page: a grid of eight fan-art tiles of Suletta and Miorine, four of them flipped to show their cut-outs. Art, tile by tile from top left: soichi, 河川敷 (tatamintatamin), DAiN, chisi (diezmil10000), SuperSonicSoda, Guin, 山田一族。 (yamada_doujin), JAZZ JACK." width="900">
  <br><sub>Batch, after a run. Each tile has a check; the round button on a finished one flips it between the original and its result.</sub>
</p>

### The short version

1. **Choose an input folder**, or drop one on the page. Its images show up as tiles.
2. **Choose an output folder.**
3. **Uncheck** anything you want left out.
4. **Click Run batch** (or press Ctrl+Return). Then go make tea.

### The details

- **The gallery** shows 20 tiles at a time; the **Show 20 more** tile at the end adds the next 20. Click a tile, or its check, to keep it in the run or leave it out. *Select all* and *Select none* do the lot.
- **Output** is the batch's own, separate from Single's: **Remove** the background, **Blur** it, or put the subject on a **Color**. The preview shows it on a sample picture. Subject comes from the sidebar, shared with Single. The **Edges** row is the same [Edge quality](Edge-quality) setting as on Single and Segment.
- **Format.** **Original**, the default, keeps each image's own format. An image only becomes PNG when its own format can't hold the result:
  - JPEG, BMP and GIF with a transparent background (no transparency, or no soft edges),
  - HEIC, which bg-be-gone reads but can't write.

  The Output card counts those, and the name preview says why. **PNG**, **WebP** and **JPEG** write every still in that one format (JPEG only with **Blur** or **Color**).
- **Rename pattern.** `{name}` is the original file name and `{n}` its number in the run, so `{name}_nobg` turns `cat.jpg` into `cat_nobg.png`. The first image's result name shows beside it as you type.
- **Nothing is ever overwritten.** If a name is taken, the result gets ` (2)`, ` (3)` and so on, even when the output folder *is* the input folder.
- **A bad file doesn't stop the run.** Each tile shows how its image went: waiting, working, done or failed. When the run ends, a short note at the bottom says how it went. If anything failed, a dialog lists each file and why, with **Open folder** to go and look.
- **Animations** (GIF, WebP and animated PNG) keep every frame and their own format; the Format choice is for stills. A running tile counts its frames.

[↑ On this page](#on-this-page)

---

## Segment: pick objects

<p align="center">
  <img src="images/using-segment.png" alt="The Segment page after Find all objects: the character and two clusters of leaves kept, with blue outlines on Source, Result showing only them, and the Objects panel on the right with their eyes open. Art by froggercube (Bluesky)." width="900">
  <br><sub>Segment after <b>Find all objects</b>, with three objects kept: the character and the leaves in two corners. Kept objects have a solid blue outline on Source, Result shows only them, and their eyes are open in the Objects panel.</sub>
</p>

Segment is one workspace: **Source**, where you click; **Result**, which shows what Save will write; and the **Objects** panel on the right, like a drawing app's layers. The button at the right end of the toolbar shows and hides it. In a wide window it docks after Result; in a narrower one it slides in over Result while you need it.

### The short version

1. **Open an image.**
2. **Click the thing you want.** A badge by the pointer always says what a click will do, before you click.
3. **Or click Find all objects** (Ctrl+Return) to have every object found for you, then click the ones to keep.
4. **Click Save…** (Ctrl+S). It saves what Result shows.

### Finding objects

- **Find all objects** scans the whole picture. A soft shimmer sweeps Source while it works, and the objects it finds arrive as **suggestions**: faint outlines, not kept yet. **Detail**, in the sidebar, sets how finely it looks; finer finds more, but takes longer. Esc stops it, and the Objects panel stays as it was.
- **Click on nothing known**, or **drag a box** around something, and a **new object** starts. Its outline shows first, as a draft, before anything is kept:
  - click to add a part (＋), Ctrl-click to take one away (−),
  - drag the box's handles to resize it,
  - Ctrl+Z steps back one point or box,
  - **Keep** (or Enter) keeps it; **Discard** (or Esc) drops it.
- **N** makes the next click or box a fresh find, even on top of objects bg-be-gone already knows.

### Keeping, un-keeping, cutting

What a click does depends on where it lands. The badge by the pointer says which, with the same glyph every time:

| Glyph | You click… | It does |
| --- | --- | --- |
| ＋ | a suggestion | **Keeps** it. |
| ○ | inside a kept object | **Un-keeps** the largest one there, whole. |
| − | with Ctrl held, on an object inside a kept one | **Cuts** it out of the kept one, leaving a hole. |
| ↩ | a hole a cut left | **Puts** the cut back. |

- **Objects inside objects:** a face sits inside a person, an eye inside the face. **Shift+scroll**, or **Up** and **Down**, walks through everything under the pointer, and the badge shows where you are (◆◇◇ *1 of 3*).
- **Whole photo**, the panel's first row, keeps everything at once. Then Ctrl-click to cut out what shouldn't be there: handy when it's easier to say what goes than what stays.
- **The Objects panel** has one row per object, with an eye to keep or un-keep it. Objects found inside another sit under it, and the arrow beside a row folds them away. The ⋮ at the panel's top has **Keep all wholes**, **Keep none** (Ctrl+Shift+A) and **Combine…**.
- **A row's own actions** (**Edit shape**, **Refine edge**, **Split…**, **Rename…**, **Delete** and more) are on a right-click, or the Menu key or Shift+F10 when the row has the focus.
- **Rename…** edits the name in place. Every place the name shows follows as you type; Enter keeps it, and Esc puts the old one back.
- **Combine** makes several kept objects one: choose *Combine…*, check them in the panel or click them, then click **Combine**.
- **Split…** does the opposite, for one object that caught several things (see [Splitting an object](#splitting-an-object)).
- **Undo and redo** (Ctrl+Z, Ctrl+Shift+Z) cover all of it, and their tooltips name the step they'll take back.

### Fixing an object's shape

Sometimes the model gets close, but not quite. **Edit shape** fixes it by hand. Point at the object and press **E**, or press Enter on its row in the Objects panel.

- **Points** (1) adds and removes points, like a new object's.
- **Paint in** (2) and **Paint out** (3) are a brush. It follows the picture's edges, so paint stops at an outline instead of spilling past it, and you see where it lands while you drag. Keep the brush's center on what you're painting. Hold **Shift** to paint the whole disc instead.
- **[** and **]** make the brush smaller and bigger.
- **Apply** (Enter) keeps the new shape; **Discard** (Esc) leaves the object as it was.

### Splitting an object

When one object caught several things, like three raccoons stacked on top of each other, **Split…** in its right-click menu makes one object of each.

- **The mode opens with the parts that don't touch already apart,** each with its outline and a number.
- **Click each thing that touches another.** The model cuts it out, and the parts update. If it took the wrong shape, **Other shape** on the bar, or a right-click on the mark, offers its other answers.
- **Drag from inside a part** to give it the pixels you cover, like an ear that went to its neighbor.
- **Drag from outside, across the object,** to cut it along your line. That's the way when the model can't tell two things apart.
- **Enter** (or **Split**) makes the parts objects, as one step Ctrl+Z takes back. **Esc** leaves everything as it was.

> The pieces keep everything the object had: its edge, its brush strokes, its refined edge, and what it cuts. Result doesn't change by a pixel when you split.

### The sidebar

| Row | What it does |
| --- | --- |
| **Model** | Which model finds objects: SAM 2.1 (Meta's Segment Anything) in Large, Base+, Small or Tiny, or the small MobileSAM. *Auto* checks your free video memory each time it loads, and takes the biggest that fits. The row says which one it picked, and why. |
| **Detail** | How finely Find all objects looks. |
| **Clean up specks and holes** | Drops stray dots and fills pinholes. Turn it off to keep tiny parts and real openings. |
| **Smooth edges** | Evens out the dotted fringe where the model is unsure. Turn it off to keep the edge exactly as found. |
| **Advanced** | Collapsed at first. It holds the three rows below. |

Inside **Advanced**:

| Row | What it does |
| --- | --- |
| **Engine** | PyTorch or ONNX Runtime, the same setting as Single's. It shows only when PyTorch is installed; [GPU support](GPU-support#pytorch-or-onnx-runtime) explains it. |
| **Show overlapping objects after** | How long to rest the pointer before faint lines show the other objects under it. |
| **Pointer labels** | *Auto* shortens the badge to its glyph once you know the ropes; *Always full* never does. |

> [!NOTE]
> **Clean up** and **Smooth edges** apply to objects found from then on. Objects you already have keep the edges they were found with.

### Edges

**The Edges button in Result's header sets the [Edge quality](Edge-quality),** the same setting as on Single and Batch. Soft, Refined and Finest work the edges of what Result shows again, for hair and fur.

- **The button beside it changes with the state:** **Compare** once edges are refined, **Stop** while they refine, **Refine again** after an edit.
- **An edit never starts a refine by itself.** Result shows the edit at once, with the model's own edges, and the footer says "out of date" until you press **Refine again**.
- **Refine edge** (**R**, or an object's right-click menu) refines just that object. Its refined edge becomes its own: Source shows it, a click on its fringe picks it, and brush strokes paint on top of it. Refine edge again takes your strokes in.

### Saving, and leaving

- **Save…** writes what Result shows, with the same background choices as Single (the button in Result's header). It waits while a find or an edit is still open, and says why beside the button. While edges are refining, stopped or out of date, it asks first: **Save when refined**, or **Save as shown**.
- **Your objects stay** when you switch pages. Leaving Segment frees the model's memory, and unfinished work picks up again when you come back. Opening another image starts fresh.

[↑ On this page](#on-this-page)

---

## Canceling, and when things go wrong

- **Esc stops what's running:** a single image, an animation, a batch, a Find all, a refine of the edges, or a first model download. On Segment, it first backs out of whatever you're in the middle of. The order is on [Hotkeys](Hotkeys#segment).
- **A refine stops differently on each page.** On Single, the level goes back to the one Result shows. On Segment, the level stays, and **Refine again** picks it up.- **Errors stay on screen** until you dismiss them, in plain words, with **Open log** for the details.
- **If the background process stops,** a banner says so, with where its log is, and offers **Restart**.

bg-be-gone remembers your folders, subject, background and window size between launches. Edge quality starts at Off on every launch.

[↑ On this page](#on-this-page)
