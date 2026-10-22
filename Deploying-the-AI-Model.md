# Deploying the AI model

The mower fetches its AI model by itself from **the newest GitHub release** of the `OMNIMOW_MODEL_REPO`
repository. So you roll out a new model by **publishing a release with the `.bin` file attached**, and
the mower swaps it in while it is running.

```
You: GitHub Release (asset: MowerAIn_seg_htp_context.bin)
        │
        ▼  2 min after boot, then every OMNIMOW_MODEL_CHECK_MIN (60) min
Mower: omnimow-update-model (systemd timer)
        │  new asset? → download → size check → old model → *.previous → atomic mv
        ▼
/opt/omnimow/models/MowerAIn_seg_htp_context.bin
        │  depth_fusion notices the changed file within 10 s
        ▼
New model loaded on the NPU (if it fails, the old one keeps running)
```

## 1. Publish a model

### With the GitHub web interface
1. Go to your repository → **Releases** → **Draft a new release**.
2. Create a new tag, e.g. `model-2026.10.20` or `v1.3-ai`.
3. Write in the description what is new (number of images, mAP, new classes).
4. Drag **`MowerAIn_seg_htp_context.bin`** into *Attach binaries*. The file name must be exactly
   `OMNIMOW_MODEL_ASSET`.
5. **Publish release.** It must not be a *pre-release* or a *draft*, because the mower reads
   `releases/latest`.

### With the GitHub CLI
```bash
gh release create model-2026.10.20 \
    /home/jovyan/work/exported_models/MowerAIn_seg_htp_context.bin \
    --repo <your-user>/<your-repo> \
    --title "AI model 2026-10-20" \
    --notes "Trained on 1,240 images. mAP50 (mask): Animal 0.91, Poop 0.78, Toy 0.83"
```

If you replace the asset with a new model within the **same** release, the mower notices that too,
because it compares the asset ID and update time, not just the tag.

## 2. Use your own repository for models

If you train your own model, have the mower fetch it from your repository instead of the default. In
`system_setup/omnimow.env`:

```bash
OMNIMOW_MODEL_REPO="<your-user>/<your-repo>"
OMNIMOW_MODEL_ASSET="MowerAIn_seg_htp_context.bin"
OMNIMOW_MODEL_CHECK_MIN=60
```

and run `sudo bash ~/omnimow/system_setup/host_setup.sh` again (the timer gets the new interval).
`omnimow.env` is linked to `/etc/omnimow/omnimow.env`, so `update_model.sh` uses the new values right
away.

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
| `Could not read the latest release …` | No network, no release yet, or a private repository without a token |
| `The latest release of … has no … attached` | The newest release has no file with the right name |
| `Downloaded file is too small to be a model` | Under 100 kB (e.g. an error page). The installed model is kept |

Status and logs:
```bash
cat /opt/omnimow/models/model_version.json
systemctl list-timers omnimow-model-update.timer
journalctl -u omnimow-model-update.service
docker compose -f ~/omnimow/system_setup/docker-compose.yml logs -f depth_fusion | grep -i model
```

## 4. Install a model manually (without a release)

For testing a model before you publish it:

```bash
# Copy it to the mower
scp MowerAIn_seg_htp_context.bin omnimow@<mower-ip>:/tmp/

# Install (file or URL)
sudo bash ~/omnimow/system_setup/host_setup.sh --model /tmp/MowerAIn_seg_htp_context.bin
```

`--model` marks the newest release as installed (`update_model.sh --mark-current`), so the hand-installed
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

`--mark-current` records the newest release as "installed", so the bad model is not fetched again. The
next release you publish is installed as usual. If you have several mowers, delete the bad release, or
publish a new release with the old `.bin`, so the other mowers don't fetch it.

## 6. Safety during deployment

* **Atomic swap:** downloaded file → `.part` → `mv`, so the mower never reads half a model.
* **Fallback:** if the new model fails to load on the NPU, the old one keeps running (see the log).
* **Order:** always test a new model (see [Testing the AI model](Testing-the-AI-Model)) before you
  publish it. The mower depends on it to see dogs.
