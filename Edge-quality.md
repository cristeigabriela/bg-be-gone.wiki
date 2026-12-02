**Edge quality decides how a cut-out's edge is drawn: the model's own, or worked again where it was unsure.** Hair, fur and lace gain the most. It's one setting for the whole window, on every page.

<p align="center">
  <img src="images/edge-quality-hair-left.png" alt="A photo of light, curly hair over black, Off beside Finest. At Off the edge is a soft, blotchy outline that cuts the loose strands off; at Finest the single strands stand clear against the black." width="900">
  <br><sub>A photo of hair, <b>Off</b> beside <b>Finest</b>, over black. Off keeps the model's blurry outline; Finest brings the loose strands back.</sub>
</p>

### On this page

1. [The four levels](#the-four-levels): what each one does and costs.
2. [Which one to pick](#which-one-to-pick)
3. [Where to find it](#where-to-find-it): Single, Batch and Segment.
4. [Compare](#compare): hold **\\** to see the model's own edges.
5. [Stop, Undo and Refine again](#stop-undo-and-refine-again)
6. [When a refine makes parts see-through](#when-a-refine-makes-parts-see-through)
7. [More examples](#more-examples)
8. [Credits](#credits)

---

## The four levels

**Refined** and **Finest** run [ViTMatte](https://github.com/hustvl/ViTMatte), a matting model: one made to solve soft, partly see-through edges. It redraws only the band of the edge where the cut-out model was unsure, and leaves the rest as it was.

| Level | What runs | What it costs |
| --- | --- | --- |
| **Off** | The cut-out model's own edge. | Nothing extra. |
| **Soft** | Alpha matting ([pymatting](https://github.com/pymatting/pymatting)), on the CPU. | A little slower: 2 to 24 s, by picture size. |
| **Refined** | ViTMatte Small, trained on Distinctions-646. | 10 to 40 s per photo on the GPU. A 99 MB download, once. About 1 GB of VRAM. |
| **Finest** | ViTMatte Base, trained on Composition-1k. | About the same time. A 369 MB download, once. About 1.8 GB of VRAM. **Non-commercial weights:** see the note below. |

> The times were measured on an AMD RX 6750 XT. Each level's line in the Edges menu says where it runs here, and its own time once it has run.

- **Refined and Finest need PyTorch.** Without it, they show in the menu, grayed, with the reason. [GPU support](GPU-support#what-runs-on-what) says which installs have PyTorch; the AppImages don't.
- **They run on the GPU when PyTorch has one.** On the CPU, a refine takes a minute or more per photo.
- **The first refine on a GPU also prepares the GPU.** That adds 10 to 14 s, and the footer says "preparing the GPU, first time only".
- **The weights download the first time you pick the level.** A toast says how much, and they run from disk after that. [Where things live](Where-things-live) says where they're kept.
- **The level starts at Off on every launch.** Nothing heavy runs until you pick it.
- **Animations get Soft at most.** Refining frame by frame flickers, and multiplies the cost.

> [!IMPORTANT]
> **Finest is for non-commercial use.** Its weights were trained on Adobe's Composition-1k dataset, whose terms allow models trained on it only for non-commercial use. Its backbone, the part of the network that reads the picture, also started from MAE's weights, which are licensed CC BY-NC 4.0. The menu marks Finest "non-commercial weights". [Credits](#credits) has the details, and Refined's dataset terms too.

[↑ On this page](#on-this-page)

---

## Which one to pick

| You want | Pick |
| --- | --- |
| The edge as the model drew it, or the fastest result | **Off** |
| Softer hair and fur without PyTorch | **Soft** |
| Hair, fur or soft edges, on photos or drawings | **Refined** first |
| The most strands back, for personal use | **Finest** |

Not sure? Pick **Refined**, then hold **\\** to [compare](#compare). If the loose strands still look cut, try **Finest**.

[↑ On this page](#on-this-page)

---

## Where to find it

**One setting, three places.** Change it on any page, and the others follow.

- **Single:** the **Edges** button in Result's header, beside **Compare**.
- **Segment:** the same button in Result's header, with an action button beside it (see [below](#segment-the-action-button)).
- **Batch:** the **Edges** row in the Output card.

<p align="center">
  <img src="https://raw.githubusercontent.com/cristeigabriela/pr-assets/bcae1fa9593330fc735e3d52c7c73da823de3e20/bg-be-gone/edges-v2/single-menu-not-downloaded-1460.png" alt="Single with the Edges menu open over Result: Off, the model's own edge; Soft, alpha matting, a little slower; Refined, ViTMatte Small on PyTorch, downloads 99 MB once; Finest, ViTMatte Base on PyTorch, downloads 369 MB once, non-commercial weights; and the note Applies at the next Generate. Photo: Basile Morin, Smiling young woman while dancing, CC BY-SA 4.0, Wikimedia Commons." width="900">
  <br><sub>The <b>Edges</b> menu on Single, before the first refine. Each level says what it runs and what it downloads.</sub>
</p>

### Single

- **Before a result,** a level you pick applies at the next **Generate**.
- **Generate shows the model's own edge first,** as fast as Off. Then the refine runs: a shimmer along the edge, and one reveal at the end.
- **On a result you have,** picking another level redoes only the edges. The cut-out model doesn't run again.
- **The footer says the step:** preparing, downloading, loading, the tiles done ("3 of 12"), then matching colors. A tile is one square of the picture; ViTMatte works through them in turn.
- **A toast says "Edges refined · hold \\ to compare",** with **Undo**, for 10 s.

<p align="center">
  <img src="https://raw.githubusercontent.com/cristeigabriela/pr-assets/9b1ecc8794f1d31ea1254ebc3c5484fb99d68aa7/bg-be-gone/edges-v2/single-generate-refined-1460.gif" alt="Single: Generate at Refined. The cut-out shows with the model's own edge, a shimmer runs along the hair while the footer counts the tiles, then the refined edge is revealed and a toast reads Edges refined, hold backslash to compare, with Undo. Photo: Basile Morin, Smiling young woman while dancing, CC BY-SA 4.0, Wikimedia Commons." width="900">
  <br><sub><b>Generate</b> at Refined: the model's own edge, the shimmer while it refines, then the reveal and the toast. The first seconds are the cut-out model loading.</sub>
</p>

### Batch

- **The Edges row** in the Output card applies to every image in the run.
- **The summary at the end** lists any file a refine made partly see-through. Open those on Single to [compare](#compare) them.

<p align="center">
  <img src="https://raw.githubusercontent.com/cristeigabriela/pr-assets/4e7fd41f9581158ccbc8ae80f2b745776d2078bc/bg-be-gone/edges-v2/batch-output-card-1460.png" alt="Batch's Output card: the preview, Remove, Blur and Color, the Format row, and the Edges row set to Off, the model's own edge." width="334">
  <br><sub>Batch's Output card, with the <b>Edges</b> row last.</sub>
</p>

### Segment

**Refined and Finest refine Result as a whole,** every kept object's edge at once.

- **An edit never starts another refine by itself.** Result shows the edit at once, with the model's own edges, and the footer says "out of date".
- **Refine again** redoes only the parts of the picture the edit changed.
- **A brush stroke wins.** A pixel a stroke fully kept or fully cut stays that way after a refine.
- **Save while edges are refining, stopped or out of date asks first:** **Save when refined**, or **Save as shown**.

#### Segment: the action button

**One button beside Edges changes with the state,** so the header never changes width:

| State | The button |
| --- | --- |
| Refined or Finest, done | **Compare**: hold it, or **\\**. |
| Refining | **Stop** (or Esc). The level stays. |
| Out of date, stopped, or failed | **Refine again**. |
| Soft, finishing / paused / failed | **Stop** / **Resume** / **Retry**. |

In a narrow window, the header folds to fit: rotate and flip become one Orientation menu, the action button shows only its icon, and then "Edges:" goes, leaving the level's name.

<p align="center">
  <img src="https://raw.githubusercontent.com/cristeigabriela/pr-assets/c7014d8dcb84d1274f4632fd3bf170826d3abbf2/bg-be-gone/edges-v2/segment-refine-1460.gif" alt="Segment, Result zoomed out to 16 percent: Refined picked from the Edges menu, a thin bar fills along the button while a shimmer runs along the edge, the refined edge is revealed, Compare is held, then a cut makes Result out of date and Refine again appears beside Edges. Photo: Basile Morin, Smiling young woman while dancing, CC BY-SA 4.0, Wikimedia Commons." width="900">
  <br><sub>One refine on Segment: the menu, the bar along the button, the shimmer, the reveal, holding <b>Compare</b>, then a cut, and <b>Refine again</b>.</sub>
</p>

[↑ On this page](#on-this-page)

---

## Compare

**Hold Compare, or the \\ key, and Result shows the model's own edges.** Let go, and the refined edges come back. It's the quickest way to judge a refine.

- **It shows them on Result's current background,** the one you picked.
- **On Single,** **\\** works anywhere on the page, unless you're typing in a text field.
- **On Segment,** **\\** works while the pointer is over Source or Result.
- **Compare is grayed** until there's a refine to compare, or while its picture is still being made. It never shows an old one.

<p align="center">
  <img src="https://raw.githubusercontent.com/cristeigabriela/pr-assets/f314d386e26f21c2243612de842a2d97ef78bdb9/bg-be-gone/edges-v2/single-compare-1460.gif" alt="Single, Result zoomed in on the hair: holding backslash switches Result to the model's own edges, and letting go brings the refined edges back. Photo: Basile Morin, Smiling young woman while dancing, CC BY-SA 4.0, Wikimedia Commons." width="900">
  <br><sub>Holding <b>\</b> on Single, zoomed in on the hair.</sub>
</p>

[↑ On this page](#on-this-page)

---

## Stop, Undo and Refine again

| You want to | Single | Segment |
| --- | --- | --- |
| Stop a refine | **Esc**, or **Cancel** in the Edges menu. The level goes back to the one Result shows. | **Stop**, or **Esc**. The level stays, and **Refine again** picks it up. |
| Take a refine back | **Undo** on the toast. | **Undo** on the toast. The edges from before come back without another refine. |

> [!NOTE]
> **Ctrl+Z doesn't undo a level.** The level belongs to the window, not to the picture, so Ctrl+Z stays for edits. Use the toast's **Undo**, or pick the level again in the menu.

### When the GPU can't

- **Out of memory:** the refine tries once more.
- **Out of memory again, or a GPU fault:** the refine stops, and a toast offers **Run on the CPU**, with about how long that takes. Nothing runs on the CPU until you say so, and only for that one refine.

[↑ On this page](#on-this-page)

---

## When a refine makes parts see-through

**ViTMatte can mistake a light, solid area for background.** A light pencil sketch on paper is the usual case: it reads the paper's gray as something to cut.

When a refine makes solid parts see-through, a toast says so: "Refined made parts see-through · Compare to check".

- **Hold Compare** to see what changed.
- **Back to Soft,** on the toast, switches to Soft.
- **It never switches by itself.** The toast stays until you answer it or close it.
- **Another level can do better.** On a hatched drawing, Refined made parts see-through, and Finest didn't.

<p align="center">
  <img src="https://raw.githubusercontent.com/cristeigabriela/pr-assets/bbd6ac3e727b711cdc020655fdad516d31d1fd7a/bg-be-gone/edges-v2/see-through-toast-1460.png" alt="Single with a light pencil drawing of a stick figure on paper: in Result, parts of its hatched body are see-through, and a toast reads Refined made parts see-through, Compare to check, with Back to Soft. The drawing was made for testing." width="900">
  <br><sub>A light pencil drawing at Refined: the toast points at <b>Compare</b>, and offers <b>Back to Soft</b>.</sub>
</p>

[↑ On this page](#on-this-page)

---

## More examples

All of them over black, so the edge shows.

<p align="center">
  <img src="images/edge-quality-hair-top.png" alt="The top of a head of light, curly hair over black, Off beside Finest. At Off the outline is a soft, lumpy band; at Finest the stray strands stand out one by one." width="900">
  <br><sub>A photo of hair, <b>Off</b> beside <b>Finest</b>: the top of the head.</sub>
</p>

<p align="center">
  <img src="images/edge-quality-hair-right.png" alt="The side of a head of light, curly hair over black, Off beside Finest. At Off the edge is a smooth, blurred wall; at Finest the curls at the edge come back." width="368">
  <br><sub>The same photo, <b>Off</b> beside <b>Finest</b>: the side of the head.</sub>
</p>

**Drawings gain too.** Against white paper, the model's own edge keeps a thin white fringe around the outlines. Refined and Finest take it away.

<p align="center">
  <img src="images/edge-quality-drawing-suletta.png" alt="A drawing of Suletta's dark blue hair over black, at Off, Refined and Finest. At Off a thin white fringe of paper runs around the outlines of the hair; at Refined and Finest the dark outline meets the black cleanly. Art by 河川敷 (@tatamintatamin), https://x.com/tatamintatamin/status/1614149362699087873" width="900">
  <br><sub>Suletta's hair at <b>Off</b>, <b>Refined</b> and <b>Finest</b>, from Single with Subject <i>Anime / illustration</i>. Art by 河川敷 (<a href="https://x.com/tatamintatamin/status/1614149362699087873">@tatamintatamin</a>).</sub>
</p>

<p align="center">
  <img src="images/edge-quality-drawing-miorine.png" alt="The tip of Miorine's long white hair over black, at Off, Refined and Finest. At Off a gray rim runs along the dark outline; at Refined and Finest the outline is clean. Art by 河川敷 (@tatamintatamin), https://x.com/tatamintatamin/status/1614149362699087873" width="900">
  <br><sub>The tip of Miorine's white hair at <b>Off</b>, <b>Refined</b> and <b>Finest</b>. Art by 河川敷 (<a href="https://x.com/tatamintatamin/status/1614149362699087873">@tatamintatamin</a>).</sub>
</p>

**On a painted drawing, Finest does the most.** At Off, a white halo of paper rings the hair, the cloak and the sword. Finest takes it away, down to the loose strands.

<p align="center">
  <img src="images/edge-quality-dain-red-hair.png" alt="A drawing of Suletta's red hair over black, Off beside Finest. At Off a white halo of paper rings the hair and its loose strands; at Finest the strands meet the black cleanly. Art by DAiN (@whoisdain), https://x.com/whoisdain/status/2096504248163000516" width="808">
  <br><sub>Suletta's red hair at <b>Off</b> and <b>Finest</b>, from Single with Subject <i>Anime / illustration</i>. Art by DAiN (<a href="https://x.com/whoisdain/status/2096504248163000516">@whoisdain</a>).</sub>
</p>

<p align="center">
  <img src="images/edge-quality-dain-white-hair.png" alt="A drawing of Miorine's white hair and horned headpiece over black, Off beside Finest. At Off a pale fringe runs along the hair's outline and the horns; at Finest the outline is clean. Art by DAiN (@whoisdain), https://x.com/whoisdain/status/2096504248163000516" width="728">
  <br><sub>Miorine's white hair at <b>Off</b> and <b>Finest</b>. Art by DAiN (<a href="https://x.com/whoisdain/status/2096504248163000516">@whoisdain</a>).</sub>
</p>

<p align="center">
  <img src="images/edge-quality-dain-cloak.png" alt="The edge of Miorine's dark cloak over black, Off beside Finest. At Off a bright white line runs along the cloak's outline; at Finest the sketchy dark edge shows as drawn. Art by DAiN (@whoisdain), https://x.com/whoisdain/status/2096504248163000516" width="808">
  <br><sub>The edge of Miorine's cloak at <b>Off</b> and <b>Finest</b>. Art by DAiN (<a href="https://x.com/whoisdain/status/2096504248163000516">@whoisdain</a>).</sub>
</p>

[↑ On this page](#on-this-page)

---

## Credits

| What | By | License |
| --- | --- | --- |
| **ViTMatte**, the matting model | Hust Vision Lab: [hustvl/ViTMatte](https://github.com/hustvl/ViTMatte). Paper: Yao, Wang, Yang and Wang, "ViTMatte: Boosting Image Matting with Pretrained Plain Vision Transformers", *Information Fusion* 103, 2024 ([arXiv 2305.15272](https://arxiv.org/abs/2305.15272)). | MIT |
| **Refined's weights:** ViTMatte Small, trained on Distinctions-646 | [hustvl/vitmatte-small-distinctions-646](https://huggingface.co/hustvl/vitmatte-small-distinctions-646). Its backbone started from [DINO](https://github.com/facebookresearch/dino)'s weights (Apache-2.0). | The model card says Apache-2.0. The [Distinctions-646 dataset](https://github.com/yuhaoliu7456/CVPR2020-HAttMatting) has no license file; its authors describe it for non-commercial and academic use. |
| **Finest's weights:** ViTMatte Base, trained on Composition-1k | [hustvl/vitmatte-base-composition-1k](https://huggingface.co/hustvl/vitmatte-base-composition-1k). Composition-1k comes from Adobe's [Deep Image Matting](https://sites.google.com/view/deepimagematting) dataset (Xu, Price, Cohen and Huang, CVPR 2017). Its backbone started from [MAE](https://github.com/facebookresearch/mae)'s weights. | The model card says Apache-2.0, but Adobe's dataset agreement allows models trained on it only for non-commercial use, and MAE is CC BY-NC 4.0. **Non-commercial use only.** |
| **ViTMatte's model code** in bg-be-gone | Ported from [Hugging Face transformers](https://github.com/huggingface/transformers) (`modeling_vitmatte.py`, `modeling_vitdet.py`), inference only. | Apache-2.0 |
| **Soft**, and the colors after a refine | [pymatting](https://github.com/pymatting/pymatting) | MIT |

> Both model cards were written by the Hugging Face team, not by ViTMatte's authors, as each card says. The weights download from Hugging Face at pinned revisions. bg-be-gone's [NOTICE](https://github.com/cristeigabriela/bg-be-gone/blob/main/NOTICE) lists them too.

[↑ On this page](#on-this-page)
