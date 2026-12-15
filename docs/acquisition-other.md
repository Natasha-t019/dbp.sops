---
hide:
  - toc
---

# Screen and Response Devices { #acquisition-other }

This page describes the participant's screen and each response device: what it is, its
buttons, and how to set it up and operate it for a session. Each site keeps the details of
its own rooms (which cable, which port, where things are stored) in its own documentation.

!!! info "One rig file per setup"
    Everything a task needs to know about the room is written once, in a **rig file**
    (a JSON file kept in DBP_Welcome as `configs/<site>/rigs/<rig>.json`): the participant's
    screen, the response devices, and how the scanner starts a run. fmri-gym, the multi-task
    battery and the cognitive tasks all read it with `--rig`. A session script names its rig
    once, on its `RIG=` line ([Session design](session-design.md#session-level-information)).

    Make or change a rig file on the stimulus computer, with the real screen, response
    devices and trigger plugged in:

    ```bash
    cd fmri_gym
    uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json
    ```

    **Measure the rig.** The short measurement checks the display, the frame timing, the
    trigger and the buttons in under a minute. It is optional before a session, but each site
    must run it at least once ([MRI SOP](mri-sop.md#preparing-the-console-room)). The long one (`--long`, about
    25 minutes) is run once per rig, and again after any change of hardware, driver or
    operating system.

    ```bash
    cd fmri_gym
    uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json --measure
    uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json --measure --long
    ```

**Which button means what** is set for each run, not by the device:

- **Multi-task battery and cognitive tasks:** by the controls file given with `--controls`,
  next to `--rig`. Every task has four device-agnostic response slots, 1 to 4, and the
  controls file says which button fills each slot
  ([Event data formats](data-management/data-format.md#response-devices-and-buttons)).
- **Games:** by the curriculum file the run names. Its name carries the device and the
  layout, for example `rushhour/all-GMPD3-stick-nav.json`.

Check the button bindings in the session script before every acquisition, and practice with
the same buttons as in the scanner.

## Participant screen { #participant-screen }

The display the participant sees: a projector and projection screen, viewed through the
mirror on the head coil, or an MR-compatible display.

**Settings for the session**

- Connect it to the stimulus computer as a **second, extended screen**. The tasks run full
  screen on that display.
- The rig file holds its size in pixels, and its **measured** width, height and distance
  from the participant's eye, so that every task draws stimuli at the same visual size.
  Measure again whenever the screen, projector or mirror setup changes.
- Position the projection screen the same way at every session, and adjust the mirror until
  the participant confirms they see the whole screen clearly.
- **MEG:** place the photodiode at the top-left corner of the screen, so that all sites
  record it at the same place ([MEG acquisition](acquisition-meg.md)).

## Game controller { #game-controller }

An MR-compatible gamepad (the preferred device is Current Designs' gamepad, named `GMPD3` in
the controls and curriculum files). It is used for the games, and can also be used for the
multi-task battery and the cognitive tasks, so that one device serves the whole session.

**Buttons**

- Face buttons **A**, **B**, **X**, **Y**
- Back triggers: **left trigger (LT)** and **right trigger (RT)**
- Sticks, for movement in the games

| Task | Controls file | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
|---|---|---|---|---|---|
| Multi-task battery (face buttons) | `mtb-GMPD3.json` | X | A (LEFT) | B (RIGHT) | Y |
| Multi-task battery (back triggers) | `mtb-triggers.json` | B | LT (LEFT) | RT (RIGHT) | A |
| WCST, VCST (the four cards, left to right) | `wcst-GMPD3.json`, `vcst-GMPD3.json` | A | B | Y | X |
| ARC, syllogism (default) | `arc-GMPD3-LRYX.json` | LT (accept / valid) | RT (reject / not valid) | | X (done reading) |
| ARC, syllogism (if the triggers do not work) | `arc-GMPD3-ABYX.json` | A (accept / valid) | B (reject / not valid) | | X (done reading) |

For syllogism, replace `arc` with `syllogism` in the file names.

**How to operate it**

- [ ] Before the participant arrives, plug the controller in, in place of the button box.
- [ ] Set its interface to the mode the rig file expects (for a Current Designs interface
      such as the 932: **joystick mode**).
- [ ] Calibrate it, once it is plugged in. The calibration measures the sticks so that the
      games read them correctly. Each calibration is saved as a new file on the stimulus
      computer (in `~/.config/fmri-gym/pads/`), and a run reads the newest file of its
      controller.
      ```bash
      cd fmri_gym
      uv run gamepad-calibration --rig ../configs/<site>/rigs/<rig>.json
      ```
- [ ] Check the buttons with the short rig measurement (or `pad_test.py` for the multi-task
      battery).
- [ ] In the scanner, give it to the participant and secure it so that it does not slide
      (for example, taped to the scan table over the linen).
- [ ] After the session, unplug it and plug the button box back in.

## Button box { #button-box }

MR-compatible buttons held in the hands: one 4-button box, or two 2-button boxes (for
example Current Designs `HHSC-2x2`), connected to the stimulus computer through an interface
(for example Current Designs 932) by USB.

**Buttons**

Buttons **1** to **4**: left hand on 1 and 2, right hand on 3 and 4.

| Task | Controls file | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
|---|---|---|---|---|---|
| Multi-task battery | `mtb-HHSC-2x2.json` | 1 | 2 (LEFT) | 3 (RIGHT) | 4 |
| WCST, VCST | `wcst-HHSC-2x2.json`, `vcst-HHSC-2x2.json` | 1 | 2 | 3 | 4 |

**How to operate it**

- [ ] Set the interface to the mode the rig file expects.
- [ ] Multi-task battery without a rig file: `setup = 'buttonbox'` in `constants.py`, and
      `RESPONSE_KEYS` lists the keys that buttons 1 to 4 send, in order
      ([Multi-task battery](mtb-instructions.md#equipment-and-connections)).
- [ ] Check before every session: open a text editor, press buttons 1 to 4 (four keys
      appear in order), then send one trigger (`t`, `5` or `=` appears). Close the editor
      before starting a task.

## Scanner trigger { #scanner-trigger }

The scanner's trigger arrives on the stimulus computer through the same interface as the
response devices, as a key press (`t`, `5` or `=`). The rig file says which key, and the
tasks wait for it before they start.

## Xbox controller (practice) { #xbox-controller }

A standard Xbox-style gamepad, used on the practice computer.

**Buttons**

The same layout as the game controller: face buttons **A**, **B**, **X**, **Y**, and the
back triggers **LT** and **RT**.

| Task | Controls file | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
|---|---|---|---|---|---|
| Multi-task battery | `mtb-triggers.json` | B | LT (LEFT) | RT (RIGHT) | A |
| WCST, VCST | `wcst_xbox.json`, `vcst_xbox.json` | A | B | Y | X |
| ARC, syllogism (default) | `arc_xbox-LRYX.json` | LT (accept / valid) | RT (reject / not valid) | | X (done reading) |
| ARC, syllogism | `arc_xbox-ABYX.json` | A (accept / valid) | B (reject / not valid) | | X (done reading) |

**How to operate it**

- [ ] Choose the controls files that put the answers on the same buttons as in the scanner
      (for example, use the ABYX files for practice if the scanner runs use ABYX).
- [ ] Multi-task battery without a rig file: `setup = 'gamepad'` in `constants.py`.
      Index fingers on the back triggers: LT = LEFT, RT = RIGHT.
- [ ] Cognitive tasks: `--input gamepad`.

## Keyboard (practice) { #keyboard }

The practice computer's keyboard.

**Buttons**

| Task | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
|---|---|---|---|---|
| Multi-task battery, `constants.py` default | D | F (LEFT) | J (RIGHT) | K |
| Multi-task battery, `mtb.json` controls file | ↑ | ↓ (LEFT) | ← (RIGHT) | → |
| Cognitive tasks (`wcst.json`, `vcst.json`, `arc.json`) | 1 | 2 | 3 | 4 (done reading for ARC and syllogism) |

**How to operate it**

- [ ] Multi-task battery: middle and index finger of each hand on D F J K, with the index
      fingers on F (LEFT) and J (RIGHT). Both hands stay on the keys for the whole run, as
      practice for keeping still in the scanner.
- [ ] Cognitive tasks: `--input keyboard` (the default).
