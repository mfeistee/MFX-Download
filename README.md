# MFX 0.5 Hardware Test · Build 0060

Open [mfx.hfe](https://github.com/mfeistee/MFX-Download/blob/main/mfx.hfe) and click **Download raw file**.

MFX boots an Akai rack sampler as a live stereo effect.

## Boot from a Gotek with FlashFloppy

You need a Gotek running FlashFloppy and a USB drive that already works with it. Keep your normal Akai boot image available so you can switch back after the test.

1. Copy `mfx.hfe` to the Gotek USB drive. In indexed mode, rename a copy to
   an unused slot such as `DSKA0001.HFE`.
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
