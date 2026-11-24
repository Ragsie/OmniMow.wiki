# Deploying the AI model

The mower fetches its AI model by itself from **the newest GitHub release with a model** of the
repository the mower was installed from (or `OMNIMOW_MODEL_REPO`, see below). So you roll out a new
model by **publishing a release with the model files attached**, and the mower swaps it in while it is
running.

Each mower fetches the file that suits its hardware (see [Installation](Installation#supported-hardware)):

| Hardware | File (release asset) | Runs on |
|----------|----------------------|---------|
| Radxa Dragon Q6A | `MowerAIn_seg_htp_context.bin` (`OMNIMOW_MODEL_ASSET`) | NPU (QNN HTP) |
| x86 mini PC, Raspberry Pi | `MowerAIn_seg.onnx` (`OMNIMOW_MODEL_ASSET_ONNX`) | CPU (onnxruntime) |

Attach **both** files to a release so every mower gets the new model. The same releases are used for
[software updates](Installation#updating-the-software): a release without model files is skipped here,
and the mower keeps the model of the newest release that has one.

```
You: GitHub Release (assets: MowerAIn_seg_htp_context.bin, MowerAIn_seg.onnx)
        │
        ▼  2 min after boot, then every OMNIMOW_MODEL_CHECK_MIN (60) min
Mower: omnimow-update-model (systemd timer)
        │  newest release with the file for this hardware: new asset? → download → size check
        │  → old model → *.previous → atomic mv
        ▼
/opt/omnimow/models/<file for this hardware>
        │  depth_fusion notices the changed file within 10 s
        ▼
New model loaded on the NPU or CPU (if it fails, the old one keeps running)
```

## 1. Publish a model

### With the GitHub web interface
1. Go to your repository → **Releases** → **Draft a new release**.
2. Create a new tag, e.g. `model-2026.10.20` or `v1.3-ai`.
3. Write in the description what is new (number of images, mAP, new classes).
4. Drag **`MowerAIn_seg_htp_context.bin`** and **`MowerAIn_seg.onnx`** into *Attach binaries*. The
   file names must be exactly `OMNIMOW_MODEL_ASSET` and `OMNIMOW_MODEL_ASSET_ONNX`.
5. **Publish release.** It must not be a *pre-release* or a *draft*: those are skipped.

You can also attach the files to a software release (made by the *OmniMow Release* workflow) afterwards:
open the release, click *Edit*, attach the files and *Update release*.

### With the GitHub CLI
```bash
gh release create model-2026.10.20 \
    /home/jovyan/work/exported_models/MowerAIn_seg_htp_context.bin \
    /home/jovyan/work/exported_models/MowerAIn_seg.onnx \
    --repo <your-user>/<your-repo> \
    --title "AI model 2026-10-20" \
    --notes "Trained on 1,240 images. mAP50 (mask): Animal 0.91, Poop 0.78, Toy 0.83"
```

Add the files to an existing release with
`gh release upload <tag> MowerAIn_seg_htp_context.bin MowerAIn_seg.onnx --repo <your-user>/<your-repo>`
(`--clobber` replaces files that are already there).

If you replace the asset with a new model within the **same** release, the mower notices that too,
because it compares the asset ID and update time, not just the tag.

## 2. Use another repository for models

The mower fetches models from the same repository as its software: the one it was installed from, or
`OMNIMOW_SOFTWARE_REPO`. If you publish your models in another repository, point the mower at it. In
`/etc/omnimow/robot.env` (or with `configure_robot.sh --set`, see [Configuration](Configuration)):

```bash
OMNIMOW_MODEL_REPO="<your-user>/<your-repo>"
OMNIMOW_MODEL_ASSET="MowerAIn_seg_htp_context.bin"
OMNIMOW_MODEL_ASSET_ONNX="MowerAIn_seg.onnx"
OMNIMOW_MODEL_CHECK_MIN=60
```

and run `sudo bash ~/omnimow/system_setup/host_setup.sh` again (the timer gets the new interval).
`update_model.sh` reads `robot.env` itself, so it uses the new values right away, and software updates
keep them.

### Private repository
Put a GitHub token with **read access to the repository contents** (fine-grained token: *Contents:
Read-only*) on the mower:

```bash
echo "github_pat_xxx" | sudo tee /etc/omnimow/github_token > /dev/null
sudo chmod 600 /etc/omnimow/github_token
```

## 3. Update right now

You don't have to wait for the timer:

```bash
sudo omnimow-update-model
```

Possible answers:
| Message | Meaning |
|---------|---------|
| `Model is up to date (<repo> <tag>)` | Already installed |
| `New model: <repo> <tag> - downloading …` → `Model <tag> installed` | Updated. depth_fusion loads it within a few seconds |
| `Could not read the releases of …` | No network, or a private repository without a token |
| `No release of … has … attached` | No published release has a file with the right name for this hardware |
| `Downloaded file is too small to be a model` | Under 100 kB (e.g. an error page). The installed model is kept |

Status and logs:
```bash
cat /opt/omnimow/models/model_version.json
systemctl list-timers omnimow-model-update.timer
journalctl -u omnimow-model-update.service
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f depth_fusion | grep -i model
```

## 4. Install a model manually (without a release)

For testing a model before you publish it. Use the file that suits the hardware (`.bin` on the Radxa,
`.onnx` on x86); the examples use the Radxa's:

```bash
# Copy it to the mower
scp MowerAIn_seg_htp_context.bin omnimow@<mower-ip>:/tmp/

# Install (file or URL)
sudo bash ~/omnimow/system_setup/host_setup.sh --model /tmp/MowerAIn_seg_htp_context.bin
```

`--model` marks the newest release with a model as installed (`update_model.sh --mark-current`), so the hand-installed
model is **only replaced by a release published later**.

Faster, without running the whole install script:

```bash
sudo cp /opt/omnimow/models/MowerAIn_seg_htp_context.bin /opt/omnimow/models/MowerAIn_seg_htp_context.bin.previous
sudo cp /tmp/MowerAIn_seg_htp_context.bin /opt/omnimow/models/MowerAIn_seg_htp_context.bin.part
sudo mv -f /opt/omnimow/models/MowerAIn_seg_htp_context.bin.part /opt/omnimow/models/MowerAIn_seg_htp_context.bin
sudo omnimow-update-model --mark-current
```
(Copy to `.part` first and then `mv` it into place, so depth_fusion never reads a half-written file.)

## 5. Rollback

The previous model is kept as `*.previous`:

```bash
cd /opt/omnimow/models
sudo cp MowerAIn_seg_htp_context.bin.previous MowerAIn_seg_htp_context.bin.part
sudo mv -f MowerAIn_seg_htp_context.bin.part MowerAIn_seg_htp_context.bin
sudo omnimow-update-model --mark-current     # record the newest release as installed
```

`--mark-current` records the newest release with a model as "installed", so the bad model is not fetched again. The
next release you publish is installed as usual. If you have several mowers, delete the bad release, or
publish a new release with the old model files, so the other mowers don't fetch it.

## 6. Safety during deployment

* **Atomic swap:** downloaded file → `.part` → `mv`, so the mower never reads half a model.
* **Fallback:** if the new model fails to load, the old one keeps running (see the log).
* **Order:** always test a new model (see [Testing the AI model](Testing-the-AI-Model)) before you
  publish it. The mower depends on it to see dogs.
