**Paste one line in a terminal, and you're done.** It downloads the AppImage, checks it, and sets it up for your GPU.

```sh
curl -fsSL https://raw.githubusercontent.com/cristeigabriela/bg-be-gone/main/get.sh | sh
```

### On this page

- [The quick install](#the-quick-install): what that line does
- [The AppImage by hand](#the-appimage-by-hand)
- [What setup adds for your GPU](#what-setup-adds-for-your-gpu)
- [From source](#from-source): `install.sh`, per distro
- [Uninstalling](#uninstalling)

---

## The quick install

`get.sh` runs five steps, and says each one as it goes:

1. **Finds** the latest release on GitHub.
2. **Downloads** its AppImage, with the size, speed and time left.
3. **Checks** it against the release's `SHA256SUMS`. A mismatch stops here, with nothing installed.
4. **Installs** it as `~/Applications/bg-be-gone.AppImage`.
5. **Sets it up** with `bg-be-gone.AppImage --setup`. Setup says what it found, and shows a menu of choices, each with its size. Enter takes the ticked ones.

Setup adds:

- **A menu entry,** and a `bg-be-gone` command in `~/.local/bin`.
- **GPU support for your card,** if there is any: see [below](#what-setup-adds-for-your-gpu).
- **The first background model** (BiRefNet General, about 1 GB), so the first cutout works offline.

A few more things worth knowing:

- **Updates come from bg-be-gone itself.** It says when a new version is out, and the AppImage replaces itself. Running the same line again works too.
- **Something failed?** It says what, and the command to retry.
- **Choices without the menu:** arguments after `sh -s --` go to setup. For example, `curl -fsSL … | sh -s -- --no-model` skips the model. `--help` lists them all.

> [!NOTE]
> With no terminal to ask in (say, from a script), setup takes the ticked choices without asking.

The first segmentation downloads a SAM model, 110 to 770 MB, sized to your GPU. [Edge quality](Edge-quality)'s Refined and Finest, with PyTorch, download theirs the first time you pick them: 99 MB and 369 MB. After that, everything works offline, train tunnels included.

[↑ Top](#on-this-page)

---

## The AppImage by hand

**One AppImage for every Linux PC.** Download `bg-be-gone-<ver>-x86_64.AppImage` from the [latest release](https://github.com/cristeigabriela/bg-be-gone/releases/latest). `<ver>` is the version number, such as `1.4.0`.

```sh
chmod +x bg-be-gone-<ver>-x86_64.AppImage
./bg-be-gone-<ver>-x86_64.AppImage --setup
```

- **`--setup` is the same setup** `get.sh` runs. Without it, the app opens, and its first start offers the same choices in a window.
- **To check the download:** `sha256sum -c SHA256SUMS --ignore-missing`, with the release's `SHA256SUMS` beside it.
- **If it says FUSE is missing,** install your distribution's FUSE 2 package (`fuse2` on Arch, `libfuse2` on Debian and Ubuntu).

<details>
<summary><b>Where did the other AppImages go?</b></summary>

Up to 1.3.0, each release had an AppImage per GPU: `cpu`, `cuda`, `rocm`, `rocm-gfx1031` and `seg`. 1.4.0 has one. It runs on the CPU as it comes, and setup adds the GPU runtime your card needs. That includes PyTorch, which no AppImage had before.

</details>

[↑ Top](#on-this-page)

---

## What setup adds for your GPU

Setup checks your GPU before it shows its menu, and ticks what suits it. What it adds lives outside the AppImage, in `~/.local/share/bg-be-gone/runtimes`, so an updated AppImage keeps it.

| Your GPU | Ticked | Download |
| --- | --- | --- |
| AMD Radeon RX 5000 to 9000 | PyTorch, AMD's ROCm build for your chip | 1.5 to 2 GB |
| NVIDIA RTX 20 or newer (GTX 16 too), driver 580 or later | PyTorch's CUDA build | about 2.8 GB |
| NVIDIA GTX 10, driver 525 or later | ONNX Runtime's CUDA build | about 1.8 GB |
| NVIDIA GTX 900, Intel, AMD integrated graphics, no GPU | Nothing: the CPU runs everything | none |

- **ONNX Runtime's GPU build is offered too,** unticked, where PyTorch covers the card. On AMD it needs your distro's ROCm 7, and a chip AMD's build has code for. If either is missing, setup says which.
- **Each one is tested before it's used.** Setup runs a small model on the GPU first. If that fails, what was there before stays, and the CPU carries on.
- **The GTX 900 series stays on the CPU on Linux:** ONNX Runtime's CUDA build for Linux starts at the GTX 10 series. On Windows, the CUDA installer covers both.

[GPU support](GPU-support) has the full picture.

[↑ Top](#on-this-page)

---

## From source

**For the latest code, or a setup you control.**

You need GTK 4, libadwaita and PyGObject from your distro, plus [uv](https://docs.astral.sh/uv/) *or* Python 3.11 or 3.12.

| Distro | Command |
| --- | --- |
| Arch, CachyOS, Manjaro, EndeavourOS | `sudo pacman -S gtk4 libadwaita python-gobject` |
| Debian, Ubuntu | `sudo apt install gir1.2-gtk-4.0 gir1.2-adw-1 python3-gi` |
| Fedora | `sudo dnf install gtk4 libadwaita python3-gobject` |

Then:

```sh
git clone https://github.com/cristeigabriela/bg-be-gone
cd bg-be-gone
./install.sh
```

`install.sh` checks that GTK 4 and libadwaita load, detects your GPU, builds the worker (the background process that runs the models), and registers the app. Start it with `bg-be-gone`, from your app menu, or with *Open With* on an image.

- **The default model:** it offers to download BiRefNet General (about 1 GB), so the first run works offline. Yes is the default.
- **PyTorch:** on an AMD Radeon RX 5000 to 9000, or an NVIDIA RTX 20 or newer (GTX 16 too) with driver 580 or later, it offers PyTorch for BiRefNet and Segment, which runs faster. Yes is the default; it says the size first (1.5 to 2.8 GB). If PyTorch can't run, it's taken out again and ONNX Runtime carries on.
- **On AMD,** it checks the ROCm provider has code for your chip, then runs a small model on the GPU before it calls acceleration working. If your distro's ROCm runtime is missing, it names the packages to install and uses the CPU. [GPU support](GPU-support#what-installsh-sets-up-per-vendor) has the details.
- **Keep the folder where it is:** the app runs from the clone. It doesn't like surprise moves; after one, run `./install.sh` again.
- **Re-running is safe,** and redetects your GPU. Run it again after a driver or ROCm upgrade.

> [!NOTE]
> Without a terminal (say, from a script), `install.sh` doesn't ask: it downloads the model and installs PyTorch. Pass the flags below to say no.

<details>
<summary><b>Options</b></summary>

| Option | Does |
| --- | --- |
| `--segment-only` | Segmentation only: skips rembg and BiRefNet. |
| `--no-model-download` | Let the app download the model on first use. |
| `--no-pytorch` | Leave PyTorch out; BiRefNet and Segment run on ONNX Runtime. |
| `BGBG_VENDOR=nvidia\|amd\|cpu` | Skip GPU detection and use this. |
| `BGBG_ROCM_WHEEL=<path>` | Use this ONNX Runtime ROCm provider instead of the stock one. See [GPU support](GPU-support#getting-your-amd-card-accelerated-anyway). |

`./install.sh --help` lists the flags, and a few more environment variables.

</details>

[↑ Top](#on-this-page)

---

## Uninstalling

**The AppImage?** Delete it, and what setup added beside it:

```sh
rm ~/Applications/bg-be-gone.AppImage ~/.local/bin/bg-be-gone
rm ~/.local/share/applications/io.github.cristeigabriela.BgBeGone.desktop
rm ~/.local/share/icons/hicolor/512x512/apps/io.github.cristeigabriela.BgBeGone.png
rm -r ~/.local/share/bg-be-gone/runtimes
```

**Installed from source?** Run `./uninstall.sh` in the clone. It removes the app menu entry, the icon and the `bg-be-gone` command.

- **`./uninstall.sh --purge`** also removes the worker's environment (PyTorch included) and PyTorch's AMD kernel cache.
- **Your models and settings stay** either way. [Where things live](Where-things-live) says where, if you'd like them gone too.

[↑ Top](#on-this-page)
