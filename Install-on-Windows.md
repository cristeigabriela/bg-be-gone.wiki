**Download Setup, run it, and you're done.** The rest of this page is for the curious, the particular, and anyone building from source.

### On this page

- [The 30-second install](#the-30-second-install)
- [Which download](#which-download): Setup, or the CUDA build for older NVIDIA cards
- [What Setup does](#what-setup-does)
- [From source](#from-source): `install.ps1` and its options
- [Uninstalling](#uninstalling)

---

## The 30-second install

1. **Download** `bg-be-gone-<ver>-win64-setup.exe` from the [latest release](https://github.com/cristeigabriela/bg-be-gone/releases/latest). `<ver>` is the version number, such as `1.4.0`.
2. **Run it.** No admin rights needed: when it asks, *Install for me only* is the default.
3. **Start bg-be-gone** from the Start Menu.

> [!NOTE]
> The files aren't code-signed yet, so SmartScreen will clutch its pearls ("Windows protected your PC"). Choose *More info*, then *Run anyway*.

That one file suits any DirectX 12 GPU (NVIDIA, AMD or Intel), and falls back to the CPU when there isn't one. If you have a recent AMD or NVIDIA card, Setup also offers to make it faster: see [What Setup does](#what-setup-does).

Each release also has a `SHA256SUMS` file, if you like to check what you downloaded.

The first segmentation downloads a SAM model, 110 to 770 MB, sized to your GPU. [Edge quality](Edge-quality)'s Refined and Finest, with PyTorch, download theirs the first time you pick them: 99 MB and 369 MB.

[↑ Top](#on-this-page)

---

## Which download

Two installers, one for nearly everyone:

| Download | Use it for |
| --- | --- |
| `bg-be-gone-<ver>-win64-setup.exe` | **The usual choice.** Any PC: DirectX 12 GPUs (NVIDIA, AMD or Intel) through DirectML, PyTorch on the cards it supports, and the CPU otherwise. |
| `bg-be-gone-<ver>-cuda-win64-setup.exe` | NVIDIA's GTX 900 and GTX 10 cards. PyTorch doesn't run on them, so this one runs the models on CUDA instead. Needs a driver with CUDA 12. |

Not sure? The first one. When in doubt, the boring answer is the right one.

> [!NOTE]
> The CUDA build's runtime has code for the GTX 900 and GTX 10 chips, checked in its files. No one has run it on those cards yet. If it fails on yours, the first installer still works there, on DirectML.

<details>
<summary><b>Where did the other downloads go?</b></summary>

Up to 1.3.0, each release had four variants, each as an installer and a zip. 1.4.0 keeps two installers:

- **`cpu`** is in the usual installer: it falls back to the CPU on its own.
- **`seg`** (Segment only) is too: Segment runs on the CPU in it.
- **The `directml` installer** is the usual one, now without `directml` in its name.
- **The portable zips** are gone. [From source](#from-source) with `-Prefix` gives you an install in a folder of your choice.

</details>

[↑ Top](#on-this-page)

---

## What Setup does

**In short:** it adds bg-be-gone to the Start Menu and *Open with*, offers to download the model now, and on a recent AMD or NVIDIA card offers PyTorch for speed.

- **Start Menu and *Open with*:** the entry is called **bg-be-gone**. It also shows up under *Open with* for every image type it reads (PNG, JPEG, WebP, GIF, AVIF, HEIC/HEIF, BMP and TIFF), without taking over your default viewer. A desktop shortcut is offered, unticked.
- **The model, during setup:** it offers to download BiRefNet General (about 1 GB), the default background-removal model. Untick it, and the app downloads it the first time you remove a background.
- **PyTorch for your GPU** (not in the CUDA build): Setup checks your GPU before it shows its options. If bg-be-gone has a PyTorch build for it, the option is there, ticked, with its download size. Saying yes is usually worth it. Details below.
- **Updates come from bg-be-gone itself.** It says when a new version is out, and **Update Now** installs it when you close bg-be-gone, or at once with **Restart to Update**.
- **Updates are safe, and quick:** the new version reuses every part that didn't change, and takes over only once it passes a start-up check. If it doesn't start, the old one stays, none the wiser.
- **Uninstalling removes only what Setup installed.** It stops if bg-be-gone is still running. Your models and settings stay.

<details>
<summary><b>The PyTorch option, in more detail</b></summary>

PyTorch runs BiRefNet and Segment's SAM models faster, and in less VRAM, than DirectML does. [GPU support](GPU-support) has the full picture.

| Your GPU | What Setup offers | Download |
| --- | --- | --- |
| AMD Radeon RX 5000 to 9000 | AMD's ROCm build of PyTorch, for your card's own chip | 1.1 to 1.6 GB |
| NVIDIA RTX 20 or newer (GTX 16 too), driver 580 or later | PyTorch's CUDA build | about 2 GB |
| Intel, AMD integrated graphics, anything else | Nothing: DirectML runs everything | none |

- **DirectML stays underneath.** If PyTorch can't run a model, DirectML takes over. If the PyTorch download or its check fails, the DirectML install still works.
- **It downloads in a console window,** so you can watch the progress, if that's your kind of thing. The window waits for Enter at the end.
- **Updates keep PyTorch** when its version didn't change. When it did, the update downloads the new one.
- **No PyTorch option on your NVIDIA card?** The driver may be older than 580. Update it, then run Setup again.

</details>

[↑ Top](#on-this-page)

---

## From source

**For the latest code, or a second install beside the first.** You need [uv](https://docs.astral.sh/uv/) and git. No admin rights.

```powershell
git clone https://github.com/cristeigabriela/bg-be-gone
cd bg-be-gone
.\install.ps1
```

If PowerShell says "running scripts is disabled on this system", run `powershell -ExecutionPolicy Bypass -File .\install.ps1` instead.

`install.ps1` sets up bg-be-gone's own copy of MSYS2 (about 1 GB), the toolkit that brings GTK to Windows, pinned to the GTK version bg-be-gone was tested on. Then it builds the worker (the background process that runs the models), adds PyTorch for your GPU where it can, adds a Start Menu entry, and downloads the default model.

- **PyTorch by default.** Before anything downloads, it says which GPU it found and what PyTorch it adds, with the size, the same way Setup does. `-NoPyTorch` skips it.
- **Re-running updates in place.** A failed worker build keeps the previous worker.
- **It never overwrites a file it didn't create.** If one is in the way, it stops before changing anything.
- **A failed step fails the install,** naming the step. It never says "Installed" just to be polite.
- **The model comes last.** Press Ctrl+C to skip it; the app downloads it on first use.

<details>
<summary><b>Options</b></summary>

| Option | Does |
| --- | --- |
| `-Variant directml\|cpu\|cuda\|seg` | The worker's ONNX Runtime: `directml` (the default, as in the usual installer, and the only one PyTorch goes on), `cuda` (as in the CUDA installer), `cpu`, or `seg` (Segment only, on the CPU). `rocm`, an older name, means `directml`. |
| `-SegmentOnly` | The same as `-Variant seg`. |
| `-NoPyTorch` | Leave PyTorch out; BiRefNet and Segment run on DirectML. |
| `-GfxArch gfx1031` | Name the AMD GPU's chip (its "gfx target") instead of detecting it. |
| `-Msys2Root C:\msys64` | Use an MSYS2 you already have. bg-be-gone never changes it: it checks the GTK packages and version, and prints the `pacman` command to run if they're missing. |
| `-Prefix <folder>`, `-ShortcutName <name>`, `-AppId <id>` | A second install beside the usual one, with its own Start Menu entry and its own window. |
| `-NoShortcut` | No Start Menu entry. It prints the command that starts the app instead. |
| `-SkipModelDownload` | Let the app download the model on first use. |

</details>

> [!NOTE]
> 💡 **Gotcha: `%` in paths.** Install paths may hold spaces, accents and even `%` signs, if you like to live dangerously. One Windows limit remains: the shell expands `%VAR%` in a file handed to a shortcut. So a photo under a folder named like `%TEMP%` has to be opened from the app, not dropped on its Start Menu entry. With `-Msys2Root`, the install folder itself must not hold a `%`.

[↑ Top](#on-this-page)

---

## Uninstalling

**Installed with Setup?** Use *Settings → Apps → Installed apps*, or **Uninstall bg-be-gone** in the Start Menu. Close bg-be-gone first: the uninstaller stops if it's still running. Your models and settings stay, in case you come back; see [Where things live](Where-things-live) to remove those by hand.

**Installed from source?** Run `.\uninstall.ps1` in the clone.

- **It removes only what `install.ps1` created,** as recorded in `<Prefix>\bg-be-gone-install.json`. Files anyone else put there stay, and nothing is removed through a junction or symbolic link.
- **It stops while bg-be-gone runs,** removing nothing.
- **`-Purge`** also removes the downloaded models, the settings, the ROCm kernel cache and the log. Every install shares those, so `-Purge` keeps them while another install still uses them, and says which.
- **`-Prefix <folder>`** uninstalls a second install made with `-Prefix`.
- **An MSYS2 passed with `-Msys2Root`** is never touched.

[↑ Top](#on-this-page)
