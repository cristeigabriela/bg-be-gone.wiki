Every keyboard shortcut and mouse gesture bg-be-gone has, by page, each with a picture of the moment it earns its keep.

**You don't need to learn any of this.** Buttons say their shortcut in their tooltip, and **F1** lists the lot. This page is for when you'd like your hands to stay put.

### On this page

1. [Everywhere](#everywhere)
2. [Single and Batch](#single-and-batch)
3. [Segment](#segment)
   - [Pointing and clicking](#pointing-and-clicking)
   - [A new object](#a-new-object)
   - [Edit shape](#edit-shape)
   - [Getting around](#getting-around)
   - [Esc, one step at a time](#esc-one-step-at-a-time)

---

## Everywhere

| Keys | Does |
| --- | --- |
| **Ctrl+O** | Open an image. |
| **Ctrl+V** | Paste an image, or an image file you copied in your file manager. (In a text field, it pastes text, as you'd hope.) |
| **Ctrl+Return** | The page's big button: **Generate** on Single, **Run batch** on Batch, **Find all objects** on Segment. |
| **Esc** | Stop what the page is running, a refine of the edges too. On Segment it backs out of things first; see [below](#esc-one-step-at-a-time). |
| **Ctrl+S** | Save the result (Single) or what Result shows (Segment). |
| **Ctrl+Page Down**, **Ctrl+Page Up** | Next page, previous page. |
| **Alt+1**, **Alt+2**, **Alt+3** | Single, Batch, Segment. |
| **Ctrl+Q**, **Ctrl+W** | Quit. During a batch it asks first, and it waits for a save to finish writing. |
| **F1** | Help, with this list in it. |

<p align="center">
  <img src="images/hotkeys-help.png" alt="The How to use bg-be-gone dialog, scrolled to where the Segment gestures end and the Keyboard &amp; mouse list begins: Ctrl+O, Ctrl+V, Ctrl+Return, Esc, page switching, and Enter or Esc in Edit shape." width="560">
  <br><sub><b>F1</b>, from any page. The keyboard list sits at the bottom, under Segment's gestures.</sub>
</p>

[↑ On this page](#on-this-page)

---

## Single and Batch

| Keys | Does |
| --- | --- |
| **Ctrl+Return** | Generate (Single), Run batch (Batch). |
| **Esc** | Cancel the run. On Batch, the images already done stay in the output folder. During a refine of the edges on Single, go back to the level Result shows. |
| **\\** (hold) | [Compare](Edge-quality#compare) on Single: Result shows the model's own edges until you let go. |
| **Scroll** | Zoom a panel, around the pointer. |
| **Drag**, or **Space**+drag | Pan a panel. |
| **Double-click** | Flip a panel between *fit* and 100%. |
| **Right-click** | Rotate, flip, fit, 100% or reset that panel. |

The mouse rows are for Single's two panels; Batch's tiles just take a click. Source and Result each keep their own view, so you can stare at one edge at 100% while the other side stays whole.

<p align="center">
  <img src="images/hotkeys-single-zoom.png" alt="Single, with the Result panel double-clicked to 100% on the edge of a drawn character's hair. Art by froggercube (Bluesky)." width="900">
  <br><sub>A <b>double-click</b> on Result jumps to 100%, and a drag brings the edge of the hair into view. Source stays as it was.</sub>
</p>

<p align="center">
  <img src="images/hotkeys-batch-running.png" alt="Batch while it runs: six fan-art tiles done, one working, one waiting, and Cancel enabled. Art, tile by tile from top left: soichi, 河川敷 (tatamintatamin), DAiN, chisi (diezmil10000), SuperSonicSoda, Guin, 山田一族。 (yamada_doujin), JAZZ JACK." width="900">
  <br><sub>Mid-batch: six tiles done, one working, one waiting its turn, and the footer counting. <b>Esc</b> here stops the run; the finished images stay in the output folder.</sub>
</p>

[↑ On this page](#on-this-page)

---

## Segment

Segment does the most, so it has the most keys. The badge beside the pointer always says what the next click will do, and it changes the moment you hold Ctrl or Shift. When in doubt, look at the badge.

### Pointing and clicking

| Keys | Does |
| --- | --- |
| **Click** | Keep a suggestion; un-keep a kept object; put back a cut. On empty ground, start a [new object](#a-new-object). |
| **Ctrl+click** | Cut the object under the pointer out of the kept one around it. |
| **Drag** | Draw a box: a new object, found inside it. |
| **Ctrl+drag** | A box whose object is cut from the kept one under it. |
| **Shift+scroll**, **Up**, **Down** | Walk through the objects stacked under the pointer: a face, the head it's on, the person it belongs to. |
| **N** | The next click or box is a fresh find, even on top of objects bg-be-gone already knows. |
| **E** | [Edit shape](#edit-shape) of the object under the pointer. |
| **R** | Refine edge of the object under the pointer. |
| **Delete** | Delete the object under the pointer. |
| **Ctrl+Z**, **Ctrl+Shift+Z** or **Ctrl+Y** | Undo, redo. The buttons' tooltips name the step. |
| **Ctrl+Shift+A** | Keep none. |
| **Right-click** | Everything for that spot: the objects there, *Find object here*, cut, Edit shape, delete, show in the list, fit, 100%. |

In the **Objects panel** on the right:

| Keys | Does |
| --- | --- |
| **E** or **Enter** on a row | Edit shape of that object. |
| **Right-click** a row, or **Menu** or **Shift+F10** on it | That row's actions: Keep or Un-keep, Edit shape, Refine edge, Split…, Rename…, Delete and more. |

<p align="center">
  <img src="images/hotkeys-segment-ctrl.png" alt="Segment with Ctrl held over a flower inside the kept character: the badge reads Cut Object 11 from Object 1, the flower is hatched, and its row is highlighted in the Objects panel. Art by froggercube (Bluesky)." width="900">
  <br><sub>Holding <b>Ctrl</b> over a flower inside the kept character: the badge switches to − Cut before you click, and the hatch shows exactly what would leave Result. Nothing happens by surprise.</sub>
</p>

<p align="center">
  <img src="images/hotkeys-segment-walk.png" alt="Segment with the badge reading 2 of 3, Object 10, over a flower in the character's hair, and Object 10's row highlighted in the Objects panel. Art by froggercube (Bluesky)." width="900">
  <br><sub><b>Shift+scroll</b> over a flower in the hair, where three objects are stacked: the badge's diamonds show which one a click would take, and its row lights up in the Objects panel.</sub>
</p>

### A new object

A click on empty ground, or a box, starts a **draft**: its outline shows before anything is kept, so you can nudge it first.

| Keys | Does |
| --- | --- |
| **Click** | Add this part (＋). |
| **Ctrl+click** | Take this part out (−). |
| **Click a point** | Remove that point. |
| **Drag** | Draw the box; drag inside it to move it, or its handles to resize it. |
| **Ctrl+Z** | Step back one point, or the box. |
| **Ctrl+Shift+Z** | Put that step back. |
| **Enter** | Keep it. |
| **Esc** | Discard it. |

<p align="center">
  <img src="images/hotkeys-segment-draft-undo.gif" alt="A box draft around the flowers in the character's hair, with a plus point and a minus point; Ctrl+Z takes back the minus point, then the plus point, then the box. Art by froggercube (Bluesky)." width="385">
  <br><sub>A box, a ＋ point and a − point, then <b>Ctrl+Z</b> three times: the − point goes, then the ＋ point, then the box itself. The outline follows each step.</sub>
</p>

<p align="center">
  <img src="images/hotkeys-segment-enter.png" alt="A new object's draft: a box around a flower in the character's hair with its outline, and the bar above reading New object, Discard and Keep. Art by froggercube (Bluesky)." width="900">
  <br><sub>A draft, ready. <b>Enter</b> keeps it, as the Keep button does, wherever the focus is on the page; <b>Esc</b> drops it.</sub>
</p>

### Edit shape

| Keys | Does |
| --- | --- |
| **1**, **2**, **3** | Points, Paint in, Paint out. |
| **[**, **]** | Smaller brush, bigger brush. |
| **Shift**+paint | Paint the brush's whole disc, instead of stopping at the picture's edges. |
| **Delete** | Remove the selected point. |
| **Ctrl+Z**, **Ctrl+Shift+Z** | Undo, redo, within the edit. |
| **Enter** | Apply. |
| **Esc** | Discard: the object stays as it was. |

<p align="center">
  <img src="images/hotkeys-segment-brush.png" alt="Edit shape on the character, with Paint in selected, a 67 px brush, and the brush ring over the top of the character's hair. Art by froggercube (Bluesky)." width="900">
  <br><sub>Edit shape with <b>2</b> (Paint in). <b>[</b> and <b>]</b> resize the ring; the number between the − and ＋ buttons is its size.</sub>
</p>

### Split

| Keys | Does |
| --- | --- |
| **Click** | Cut out the shape under the pointer as a part. A click on a suggested (hollow) mark keeps it; a click on a solid mark removes it. |
| **Right-click** a mark | The model's other shapes for that click. |
| **Drag** from inside a part | Give the pixels you cover to that part. |
| **Drag** from outside, across the object | Cut it along the line. |
| **Ctrl+Z** | Take back the last click or drag. |
| **Enter** | Split. |
| **Esc** | Leave Split; nothing changes. |

### Getting around

| Keys | Does |
| --- | --- |
| **Scroll** | Zoom, around the pointer. |
| **Space**+drag, or **middle-drag** | Pan. |
| **\\** (hold) | [Compare](Edge-quality#compare), with the pointer over Source or Result: Result shows the model's own edges until you let go. |
| **Ctrl+Return** | Find all objects. |
| **Ctrl+S** | Save what Result shows. |

<p align="center">
  <img src="images/hotkeys-segment-pan.gif" alt="Source zoomed in on the character's face, panning down to the hand and sweater while Space is held; the pointer's badge hides during the pan. Art by froggercube (Bluesky)." width="385">
  <br><sub>Zoomed in, hold <b>Space</b> and drag. The badge steps aside while you pan, so a stray click can't keep anything.</sub>
</p>

### Esc, one step at a time

Esc on Segment backs out of one thing per press, nearest first:

1. a pending **N**,
2. a new object's draft,
3. Combine,
4. Split,
5. a question the page asked,
6. Edit shape,
7. a running **Find all objects**,
8. finds still running,
9. edges being refined, or Soft's edges finishing: they stop, and the level stays.

So a stray Esc never throws away more than the thing you were looking at.

<p align="center">
  <img src="images/hotkeys-segment-esc.png" alt="Find all objects running: the button reads Finding… 496 / 1024, Cancel sits beside it, and the footer says Esc cancels Find all. Art by froggercube (Bluesky)." width="900">
  <br><sub>Find all objects at work: a shimmer sweeps Source and the button counts. <b>Esc</b> (or Cancel) stops it, and the Objects panel stays as it was.</sub>
</p>

[↑ On this page](#on-this-page)
