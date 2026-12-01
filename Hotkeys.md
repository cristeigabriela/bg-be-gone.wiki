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
| **Esc** | Stop what the page is running. On Segment it backs out of things first; see [below](#esc-one-step-at-a-time). |
| **Ctrl+S** | Save the result (Single) or what Result shows (Segment). |
| **Ctrl+Page Down**, **Ctrl+Page Up** | Next page, previous page. |
| **Alt+1**, **Alt+2**, **Alt+3** | Single, Batch, Segment. |
| **Ctrl+Q**, **Ctrl+W** | Quit. During a batch it asks first, and it waits for a save to finish writing. |
| **F1** | Help, with this list in it. |

<p align="center">
  <img src="images/hotkeys-help.png" alt="The help dialog, listing the keyboard shortcuts" width="560">
  <br><sub><b>F1</b>, from any page. The keyboard list sits at the bottom, under Segment's gestures.</sub>
</p>

[↑ On this page](#on-this-page)

---

## Single and Batch

| Keys | Does |
| --- | --- |
| **Ctrl+Return** | Generate (Single), Run batch (Batch). |
| **Esc** | Cancel the run. On Batch, the images already done stay in the output folder. |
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
| **Delete** | Delete the object under the pointer. |
| **Ctrl+Z**, **Ctrl+Shift+Z** or **Ctrl+Y** | Undo, redo. The buttons' tooltips name the step. |
| **Ctrl+Shift+A** | Keep none. |
| **Right-click** | Everything for that spot: the objects there, *Find object here*, cut, Edit shape, delete, show in the list, fit, 100%. |

In the **Objects list**, **E** or **Enter** on a row opens Edit shape for it.

<p align="center">
  <img src="images/hotkeys-segment-ctrl.png" alt="Segment with Ctrl held over a kept object: the badge reads Cut, naming the part and the object it comes out of. Art by froggercube (Bluesky)." width="900">
  <br><sub>Holding <b>Ctrl</b> over a kept object: the badge switches from ＋ Keep to − Cut before you click, so nothing happens by surprise.</sub>
</p>

<p align="center">
  <img src="images/hotkeys-segment-walk.png" alt="Segment with the badge showing 2 of 3 while walking through stacked objects. Art by froggercube (Bluesky)." width="900">
  <br><sub><b>Shift+scroll</b> over a spot with three objects stacked: the badge's diamonds show which one a click would take.</sub>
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
  <img src="images/hotkeys-segment-draft-undo.gif" alt="A box draft with three points; Ctrl+Z removes them one at a time. Art by froggercube (Bluesky)." width="900">
  <br><sub>A box and a few clicks, then <b>Ctrl+Z</b> three times: each press takes back the last point, and the outline follows.</sub>
</p>

<p align="center">
  <img src="images/hotkeys-segment-enter.png" alt="A new object's draft outline, with the bar above reading New object, Discard and Keep. Art by froggercube (Bluesky)." width="900">
  <br><sub>A draft, ready. <b>Enter</b> keeps it, as the Keep button does; <b>Esc</b> drops it.</sub>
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
  <img src="images/hotkeys-segment-brush.png" alt="Edit shape with Paint in selected and the brush ring over the drawing. Art by froggercube (Bluesky)." width="900">
  <br><sub>Edit shape with <b>2</b> (Paint in). <b>[</b> and <b>]</b> resize the ring; the number between the − and ＋ buttons is its size.</sub>
</p>

### Getting around

| Keys | Does |
| --- | --- |
| **Scroll** | Zoom, around the pointer. |
| **Space**+drag, or **middle-drag** | Pan. |
| **Ctrl+Return** | Find all objects. |
| **Ctrl+S** | Save what Result shows. |

<p align="center">
  <img src="images/hotkeys-segment-pan.gif" alt="Segment zoomed in, panning across the drawing while Space is held. Art by froggercube (Bluesky)." width="900">
  <br><sub>Zoomed in, hold <b>Space</b> and drag. The badge steps aside while you pan, so a stray click can't keep anything.</sub>
</p>

### Esc, one step at a time

Esc on Segment backs out of one thing per press, nearest first:

1. a pending **N**,
2. a new object's draft,
3. Combine,
4. a question the page asked,
5. Edit shape,
6. a running **Find all objects**,
7. finds still running.

So a stray Esc never throws away more than the thing you were looking at.

<p align="center">
  <img src="images/hotkeys-segment-esc.png" alt="Find all objects running: a shimmer sweeps the drawing, and Cancel sits beside the button. Art by froggercube (Bluesky)." width="900">
  <br><sub>Find all objects at work: the shimmer sweeps Source. <b>Esc</b> (or Cancel) stops it, and the list stays as it was.</sub>
</p>

[↑ On this page](#on-this-page)
