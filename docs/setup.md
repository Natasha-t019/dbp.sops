---
hide:
  - toc
---

# Setup { #setup }

Do these steps **once**, when a site sets up a new stimulus computer or a new acquisition
setup (a "rig"), before its first session. Redo the rig measurement after any change of
hardware, driver or operating system.

## Install the codebase { #install }

All the task software comes together in the **DBP_Welcome** repository, which pins the
versions of the toolboxes that every site uses. Install it on the stimulus computer (and on
the practice computer).

- [ ] Get DBP_Welcome and install it as its README describes.
- [ ] Check that the DBP_Welcome folder holds the toolboxes the sessions call:

    | Folder | What it runs |
    |---|---|
    | `fmri_gym` | the games, the rig setup and measurement, and the controller calibration |
    | `dbp_mtb` | the multi-task battery |
    | `dbp_meg` | the MEG tasks |
    | `eyelink_track` | the eye-tracker calibration and recording |
    | `scheduler` | the session scheduler, which writes the session scripts |
    | `configs/<site>/rigs/` | the rig files of each site |

- [ ] Note the full path of the DBP_Welcome folder. The session scripts name it on their
      first lines ([Session design](session-design.md#session-level-information)).

*To be completed: the installation commands, once they are taken from the DBP_Welcome
README.*

## Set up the rig file { #rig-file }

A **rig file** describes one acquisition setup: the participant's screen (its size in
pixels, and its measured width, height and distance from the eye), the response devices,
and how the scanner starts a run. fmri-gym, the multi-task battery and the cognitive tasks
all read it with `--rig`. Each setup has its own file, kept in DBP_Welcome as
`configs/<site>/rigs/<rig>.json`.

- [ ] On the stimulus computer, plug in the real participant screen, the response devices
      and the trigger.
- [ ] Measure the screen's width and height, and its distance from the participant's eye
      (through the mirror, if there is one).
- [ ] Make the rig file with fmri-gym's form, which checks every field. The file is made if
      it does not exist yet.

    ```bash
    cd fmri_gym
    uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json
    ```

- [ ] Put the rig file's path on the `RIG=` line of your session scripts.

## Measure the rig { #rig-measurement }

The measurement plays short tests on the rig and records their results: the display, the
frame timing, the trigger, the response devices and the photodiode.

- [ ] Run the **long** measurement once for a new rig. It takes about 25 minutes.

    ```bash
    cd fmri_gym
    uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json --measure --long
    ```

- [ ] Run the short measurement at least once too. It takes under a minute; most of it is
      pressing the buttons that the screen asks for. Running it again before a session is
      optional ([MRI SOP](mri-sop.md#preparing-the-console-room)).

    ```bash
    cd fmri_gym
    uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json --measure
    ```

The results are saved in the rig's `data_root`, under the subject `sub-rig`, and listed in
`rigmeasurements.tsv` in that folder.

## Calibrate the controller { #controller-calibration }

The calibration measures the sticks of the game controller, so that the games read them
correctly.

- [ ] Plug in the controller and set its interface to the mode the rig file expects (for a
      Current Designs interface such as the 932: joystick mode).
- [ ] Run the calibration and follow the instructions on the screen:

    ```bash
    cd fmri_gym
    uv run gamepad-calibration --rig ../configs/<site>/rigs/<rig>.json
    ```

Each calibration is saved as a new file in `~/.config/fmri-gym/pads/` on that computer,
and a run reads the newest file of its controller. Before each session, calibrate again as
the [MRI SOP](mri-sop.md#controller-calibration) describes.

The controller's buttons and settings are described in
[Screen and Response Devices](acquisition-other.md#game-controller).
