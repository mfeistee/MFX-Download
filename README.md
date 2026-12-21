# MFX 0.5 Hardware Test · Build 0060

MFX boots an Akai rack sampler as a live stereo effect.

## Download the firmware

Open [mfx.hfe](mfx.hfe) or [mfx.img](mfx.img) and click **Download raw file**. You only need one image.

## Boot from a Gotek with FlashFloppy

You need a Gotek running FlashFloppy and a USB drive that already works with it. Keep your normal Akai boot image available so you can switch back after the test. The HFE and raw Akai IMG contain the same firmware.

1. Copy `mfx.hfe` or `mfx.img` to the Gotek USB drive. In indexed mode,
   rename a copy to an unused slot such as `DSKA0001.HFE` or `DSKA0001.IMG`.
2. Connect your interface's stereo line outputs to the sampler's analog left and
   right inputs. Connect the sampler's stereo mix outputs to your interface's
   line inputs. Start with the return level down and avoid routing the return
   back into the same send.
3. Select the image on the Gotek, then power up or restart the sampler. Wait for
   the MFX splash and TONE page. Input monitoring starts automatically.
4. Send a stereo loop and raise the return level. F1 opens Tone, F2 Delay and
   F3 Route. F4–F8 toggle global bypass. Use the cursor keys and datawheel to edit.
5. To return to the original OS, select your normal boot image or remove the
   MFX disk image and power cycle. This package boots from disk.

## FlashFloppy settings for IMG

Set `host = akai` in the active `FF.CFG` so FlashFloppy recognizes the raw
Akai HD format. See the [FlashFloppy Akai guide](https://github.com/keirf/flashfloppy/wiki/Host-Platforms#akai).

## Updating the download files

Repository maintainers can replace an image using **Add file → Upload files**. Keep the filename `mfx.hfe` or `mfx.img`, then click **Commit changes** to publish the replacement. Upload the matching HFE and IMG together for each build and update the build number in this README.
