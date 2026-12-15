---
hide:
  - toc
---

# MRI SOP { #mri-sop }

!!! info "Scope"
    These steps apply at every site. Rooms, equipment and safety rules differ between
    scanners: **your site's own MR safety procedure always comes first.** Keep the details of
    your own rooms (which computer, which cable, where things are stored, local volume
    settings) in your site's own documentation, and follow this page for the order and the
    content of each step.

This page outlines the end-to-end session workflow, covering preparations from the day
prior, the scan procedure itself, and post-session steps. The scanner and its sequences are described in [MRI Sequence](acquisition-mri.md), and the plan
of each session in [Session design](session-design.md).

## Before the session { #before-the-session }

### Session plan

- [ ] Check the session plan, as [Session design](session-design.md#session-plan) describes:
      the participant's label and session number, the rig file, the button bindings, and
      the runs planned and their expected length.

### Scan room

- [ ] Check yourself for loose or removable metal before you go into the scan room.
- [ ] Remove the phantom from the scanner.
- [ ] Prepare the scan table: fresh linen, and a fresh pillow case on the head pillow.
- [ ] Prepare hearing protection: earplugs, or MR-compatible earphones with fresh ear tips
      if the session has audio.
- [ ] Prepare the foam pads that stabilize the head, with hygienic covers.
- [ ] Mount the mirror so that the participant can see the projector display. Choose the
      appropriate mirror if using the eye tracker.
- [ ] Set up the eye tracker in the scanner as your site's instructions describe.
- [ ] Position the projection screen correctly, or check the MR-compatible display.
- [ ] Plug in the game controller in place of the button box, if the session has games or
      tasks answered with the controller.
- [ ] Check that the earphones receive sound. The volume can be adjusted later by coordinating with the
      participant.

## Practice session { #practice-session }

Every participant learns the tasks outside the scanner before they are scanned on them,
on the same day or a few days before. Practice can be spread over several sessions. In the
scanner there is no time to learn a task.

| Part | How | Length |
|---|---|---|
| Multi-task battery | the 12 practice runs ([Multi-task battery, Practice](mtb-instructions.md#practice)) | 45 to 60 minutes |
| Cognitive tasks | run 0 of each task, after its instructions ([Common cognitive tasks, Practice](cognitive-tasks.md#practice-general)) | up to 7 minutes per task |
| Video games | the fmri-gym video games practice session ([Common video games](games.md)) | |

Those pages give the text to read to the participant before each task. The multi-task
battery page also gives the score to look for after each practice run.

**One script for the whole practice.** DBP_Welcome has a session script that plays the
practice runs one after the other:

```bash
cd DBP_Welcome
SUBJECT=sub-XX01 sh configs/examples/sessions/practice.sh
```

It plays the 12 practice runs of the multi-task battery, then run 0 of WCST, VCST and ARC.
The syllogism practice is started on its own
([command](cognitive-tasks.md#syllogism-practice)).

- Before each run the terminal shows the run's name and waits: read the task's
  instructions to the participant, then press Enter. `s` then Enter skips the run.
- After each run, press Enter to go on, or `a` then Enter to play it again.
- To use another rig file than the default, add `RIG=<rig file>` before `sh`.
- Practice with the same buttons as in the scanner: if needed, copy the script and change
  its `--controls` files.

**After the practice:** copy the participant's data to your site's storage, and add the
practice runs to the recording tracker with the modality `behavioral`
([Data collection](#data-collection)).

## Preparing the console room { #preparing-the-console-room }

- [ ] Connect the stimulus computer to the scanner's display, response devices and trigger.
- [ ] Start the eye tracker's computer (the Host PC), connect it to the stimulus computer,
      and open its camera view.
- [ ] Set the response device to the mode that the rig file expects.
- [ ] *Optional:* run the short rig measurement, which checks the display, timing, trigger
      and buttons in under a minute. It is optional before a session, but each site must run
      it at least once ([Setup](setup.md#rig-measurement)):
      `cd fmri_gym && uv run rig-setup --rig ../configs/<site>/rigs/<rig>.json --measure`
- [ ] Start the screen recording (OBS), if your site records the stimulus screen.
- [ ] Turn on the audio and the projector or display.
- [ ] Register the participant on the scanner console. Ensure not to enter any identifying
      participant information when registering the participant.

## Preparing the participant for the scan { #preparing-the-participant-for-the-scan }

### Before the scan room

**First session**

- [ ] The participant reads and signs the consent form.
- [ ] The participant does the [practice session](#practice-session), if it was not done on an earlier day.
      Note that practice sessions may also be required for subsequent sessions, if any new
      games or tasks are added.

**Every session**

- [ ] The participant fills out the MRI safety screening form.
- [ ] Have the participant change into scrubs and ensure they are completely free of metal
      before proceeding.
- [ ] Verbally verify that all metallic and electronic items have been removed, including
      phones, keys, wallets or cards, jewelry, hairpins, belts, glasses, and hearing aids.
- [ ] Metal screening (ferromagnetic detection and/or screening using a metal detector), as
      your site's MR safety procedure requires.

### In the scanner

- [ ] The participant puts in the earphones, or earplugs (if not using audio for the session).
- [ ] Adjust the earphone volume by coordinating with the participant. Ensure that the
      amplifier and stimulus computer volume is low to begin with, so as not to blast audio
      in the participant's ears.
- [ ] As the participant lies down, insert the foam pads around the head until it is
      secure and comfortable.

**Limit head motion.** Head motion is one of the most common sources of artifacts, and
correcting it afterwards leaves residual artifacts, so prevent it at the source:

- [ ] Tell the participant how important it is to keep the head still during every scan,
      and that they can move a little between runs when you tell them so.
- [ ] Fill the gaps between the head and the head coil with the foam pads, so that the head
      rests snugly without pressure.
- [ ] Prepare a strip of medical tape long enough to go from one side of the head coil,
      across the forehead, to the other side. Only its two ends must be sticky: the middle
      must **not** stick to the participant's forehead (illustration below).
- [ ] Stick the ends to the two sides of the head coil, so that the non-sticky middle rests
      lightly across the forehead. The tape does not hold the head: any head motion makes it
      rub slightly on the skin, which gives tangible feedback to the participant and makes
      them aware of the motion so that you can correct it.

<figure markdown>
![Panel 1: a strip of medical tape with sticky ends and a non-sticky middle. Panel 2: the strip across the forehead, its sticky ends attached to the two sides of the head coil](assets/images/medical_tape_prep.svg){ width="900" }
<figcaption>Preparing the tape: only the ends are sticky, and the middle rests on the forehead without sticking.</figcaption>
</figure>

<figure markdown>
![Medical tape applied from one side of the head coil, across the forehead, to the other side](assets/images/medical_tape_krause2019.jpg){ width="420" }
<figcaption>How the medical tape is applied (picture taken in a mock scanner). From Krause et al. (2019), Active head motion reduction in magnetic resonance imaging using tactile feedback, <em>Human Brain Mapping</em> 40:4026–4037, <a href="https://doi.org/10.1002/hbm.24683">doi:10.1002/hbm.24683</a>, CC BY 4.0.</figcaption>
</figure>

- [ ] Finish positioning the participant:
    - Attach the head coil.
    - Laser alignment, with the participant's eyes closed and shielded.
    - Attach the mirror, and adjust it until the participant confirms they see the whole
      screen clearly.
    - Give the game controller to the participant, and secure it so that it does not slide.
    - Give the participant the emergency squeeze ball, within reach. Explain to them how to use
      it, especially if it is their first session.
    - Ensure that the participant is comfortable (for example, ask if they need pads under or on
      the side of their elbows, a foam wedge for leg support, a blanket, etc.).
    - Move the participant to the isocenter.
    - Intercom check from the console room: the participant hears you, can answer, and
      knows when to use the squeeze ball.

## Calibration runs { #calibration-runs }

### Controller calibration

Done **before the participant arrives**, once the controller is plugged in (see
[Scan room](#scan-room)). It measures the controller's sticks so that the games read them
correctly.

```bash
cd fmri_gym
uv run gamepad-calibration --rig ../configs/<site>/rigs/<rig>.json
```

Each calibration is saved as a new file on that computer, and a run uses the newest one.

### Eye-tracker calibration

Done once the participant is in position, as the **first run of the session script**.
The session design plans another calibration run every 20 minutes
([rules of session design](session-design.md#5-rules-of-session-design)).

1. Tell the participant to follow the dot that will appear on the screen.
2. In the scan room, adjust the eye tracker's camera, while the operator reports the image
   quality and focus from the eye tracker's computer.
3. Operator: start the session script. Its first run is the calibration; the screen shows
   "Waiting for the start trigger...".
4. Press the start key (`START_KEY` in eyelink-track's `config.py`), or let the scanner's
   trigger start it if your site sends it to the stimulus computer.
5. Adjust the pupil threshold (↑ ↓) and the corneal reflection threshold (+ −) until both
   are tracked steadily. For a participant who wears glasses, try *Auto Threshold* first.
6. Press **C** to calibrate. On the first dot only, press Enter (or Space) when the
   participant's gaze is stable on it.
7. Press **V** to validate: the dots appear again. On the first dot only, press Enter (or
   Space) when the participant's gaze is stable on it.
8. Press **O** (the letter) to start recording. The window closes.
9. In the terminal that runs the session, press Enter. The first task run then starts
   with the eye tracker recording (the eye tracker's computer shows *Record*).

Give each calibration of a session its own run number (`--run`): a file with the same
name is replaced without a warning.

## Scanning { #scanning }

### Order of the scans

1. Localizer (head scout), and slice planning. Check that the cerebellum and the temporal
   poles are covered on a para-sagittal view ([coverage](acquisition-mri.md#coverage-orientation)).
2. The anatomical and fieldmap scans that the session plan lists
   ([MRI Sequence](acquisition-mri.md)).
3. The tasks and games, one run at a time, in the order the session script lists them
   (see [Each functional run](#each-functional-run)).

### Each functional run

One **researcher** runs the stimulus computer, and the **other researcher or the MR staff**
(the *console operator*) run the scanner console.

1. Researcher: announce the next run to the console operator: task, run number and series name
   (for example `func-bold_task-wcst_run-03`).
2. Console operator: queue the sequence, and check that the series name matches exactly
   ([ReproIn](https://github.com/ReproNim/reproin) naming).
3. Researcher: remind the participant of the task or game, then arm the task so that it
   waits for the scanner's trigger. Some programs wait for the experimenter first:
    - **Multi-task battery:** press Enter on the stimulus computer.
    - **Cognitive tasks:** press Space. The participant sees the instructions, and the task
      then waits for the trigger.
    - **fmri-gym (video games):** press Enter. The task is then armed and ready to be
      triggered by the scanner.
4. Console operator: start the scan. The first trigger starts the task.
5. During the run: the researcher monitors responses, eye tracking, display and timing;
   the console operator monitors image quality and motion.
6. After the run: note it in the participant log (e.g. lab notebook and scanning sheet), and check in with the participant.

### Stopped and repeated runs

A run is stopped when the participant squeezes the ball, the task crashes, the trigger
is missed, the display or responses fail, or motion is excessive.

- **In the scanner's acquisition software (on the scanner console), copy the interrupted
  sequence and run it again with exactly the same
  name, including the same `_run-<NN>`.** Do not rename it or move to the next run number.
- When several series have the same name, only the last one is kept at BIDS conversion
  (the earlier ones get a `__dup` suffix), so the last acquisition under a name must be
  the good one.
- Restart the task with the **same run number**, so that its files match the kept scan.
- Write the interrupted series number, the time and the reason in the participant log.

### Breaks

Offer the participant a chance to move a little between runs. If they come out of the
scanner, when they return:

- [ ] Repeat the metal screening, and check yourself for metal before going back into the scan room.
- [ ] Position the participant again, as in [In the scanner](#in-the-scanner).
- [ ] Check the eye tracker's camera image, and adjust focus and image quality if needed.
- [ ] Intercom check.
- [ ] Before any task or game: run the localizer again, then the fieldmap scans.
- [ ] Note the break in the participant log (e.g. lab notebook and scanning sheet).

## After the scan { #after-the-scan }

### The participant

- [ ] Tell the participant that the scan is done, and move the scan table out slowly.
- [ ] Take back the controller and/or any response devices, then remove the mirror and the head coil.
- [ ] Remove anything used to limit head motion, and help the participant sit up slowly. Check for dizziness.
- [ ] Take back the earphones.
- [ ] Escort the participant out of the magnet room, and return their belongings.
- [ ] Debrief the participant.
- [ ] Follow the site-specific process for participant compensation.
- [ ] Schedule the next sessions, if there are any.

### The scan room and console room

- [ ] Dispose of the linen and trash.
- [ ] Clean the table, the head coil and the foam pads.
- [ ] Put back the phantom and the head coil, and do the laser alignment.
- [ ] Unplug the controller **and** plug the button box and/or response devices back in.
- [ ] Take the eye tracker out of the scanner and store it with its camera cover on. Store
      its mirror so that the surface touches nothing.
- [ ] Stop the screen recording.
- [ ] Check the rooms for anything left behind.

## Data collection { #data-collection }

The task programs log what they ran, but not why a run was stopped, that a break was
taken, or that the display flickered. Only the people in the room can write that down.

!!! warning "These records stay at your site"
    A filled-in log names participants and session dates. Keep it in your site's own
    storage, never on this website or its repository.

### During the session: the participant log

The participant log is the record kept during the session, for example a lab notebook and
a scanning sheet.

- When the participant arrives: the participant and the **session number**.
- During the scan, as it happens: run numbers, series numbers, repeats and their reasons,
  tasks and games, breaks, and anything unusual.
- What the task pages ask for, such as the multi-task battery's block order
  ([scan session checklist](mtb-instructions.md#scan-session-checklist)).

### After the session: the recording tracker

A spreadsheet with one row per recorded run, kept by each site: date, participant,
session, run, modality (`fMRI`, `MEG` or `behavioral`), family, task, minutes, whether
there is eye tracking and a screen recording, and notes. Its summary sheet gives the hours
of each task per participant.

### Copying the data

- [ ] Copy the session's data from the stimulus computer to your site's storage.
- [ ] Compare the copy with the original (number of files, total size) before deleting
      anything from the stimulus computer.

| Recorded by | Where on the stimulus computer |
|---|---|
| Games (fmri-gym) | `<data_root>/sub-XX01/ses-NNN/beh/`, one folder per run |
| Multi-task battery | with `--rig`: `<data_root>/dbp_mtb/<set>/<participant>/` ([details](mtb-instructions.md#after-the-session-and-troubleshooting)) |
| Cognitive tasks | with `--rig`: `<data_root>/dbp_cog_fmri/` ([details](cognitive-tasks.md#how-to-run)) |
| Eye tracker | the `.edf` files, in the folder given with `--directory` |
| Screen recording | the recording folder of OBS |
| Session script | the folders on its `DATA_DIR` and `SESSION_DIR` lines ([details](session-design.md#session-level-information)) |

`data_root` is set in the rig file. The scanner's images follow your site's own route.

## To be defined { #to-be-defined }

- [ ] The practice of the video games, and how long each cognitive-task practice lasts.
- [ ] The session label of a practice session.
- [ ] Which fieldmap scans are run after a break, and whether the eye tracker is calibrated again then.
- [ ] When the eye-tracker calibration happens relative to the localizer and anatomical scans.
- [ ] The validation error that is accepted (average, and worst point).
- [ ] Maximum number of restarts of a run per session.
- [ ] Naming of the behavioral and eye-tracking files of restarted runs, so that every attempt is kept.
- [ ] Where each site stores its participant log and recording tracker.
