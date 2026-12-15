---
hide:
  - toc
---

# Recruitment and Screening { #recruitment }

## Overview

This page documents the shared eligibility criteria, demographic intake, video game familiarity assessment, and modality-specific safety and compatibility checks.

!!! note "Site-specific adaptations"

    Individual acquisition sites adapt site-dependent items (e.g. the required study language, ethics-approved recruitment materials, and local MRI/MEG safety forms) according to institutional guidelines.

## Eligibility criteria

### Inclusion criteria

All of the following criteria must be answered **Yes**:

- Adult aged 18 to 60 years
- Information and informed consent form presented and signed
- Normal or corrected-to-normal vision
- Fluent in the study/site language (native or non-native; e.g., French-speaking at French sites)
- No history of neurological or psychiatric disorders
- No hearing, language, or learning disorders
- No history of medication or drug abuse
- Prior experience with video games (familiar but non-expert, see below)

### Exclusion criteria

All of the following criteria must be answered **No**:

- Severe motor impairment likely to interfere with behavioral responses (such as pressing a button)
- Severe sensory or cognitive impairment preventing understanding of the experimental instructions
- MRI contraindication such as claustrophobia, cardiac pacemaker, or unknown metallic objects in the body (see separate local MRI safety screening form)
- Tattoo or permanent metallic implant (such as dental braces or retainers) above the chest
- Current pregnancy, confirmed or suspected

## Demographic information

The following demographic details are collected:

- **Age**
- **Biological sex** (assigned at birth)
- **Gender** (self-reported)
- **Dominant hand** (handedness)
- **Highest level of education**
- **Languages spoken**, self-rated proficiency (1–10 scale), and age of acquisition for each language

## Video game familiarity assessment

### Peak weekly hours by genre

For each genre below, record the number of hours per week the participant played during the period when they played that genre the most:

- Adventure / action-RPG
- Sports / driving
- Real-time strategy (RTS) / MOBA
- Turn-based strategy / simulation / puzzle
- Music / rhythm
- Other game genres

### Experience with specific games

Ask: *"Have you ever played this game (or similar games) before? If yes, how many hours per week did you play it during the period when you played it the most?"*

- Doom
- LiquidSort
- BubblePop
- Sliding block puzzle *(e.g., Rush Hour)*
- Minecraft
- Baba Is You *(cf. Baba Is Auto)*
- Procedurally generated roguelikes
- Racing kart games
- Tank shooter

### Lifetime controller experience

- Estimated total hours using a **physical game controller / gamepad** over the participant's lifetime
- Estimated total hours using a **virtual controller on a smartphone** over the participant's lifetime

### Online screening questionnaire (Qualtrics)
Video game familiarity assessment is available as a ready-to-use Qualtrics survey.

- **Preview the questionnaire (PDF)**: [dbp-screening-survey.pdf](assets/pdfs/dbp-screening-survey.pdf)
- **Live survey (reference version)**: https://fpse.qualtrics.com/jfe/form/SV_b8aPATNcVDmwQgS
- **Copy for your own Qualtrics account**: [dbp-screening-survey.qsf](assets/qualtrics/dbp-screening-survey.qsf)
  
      In Qualtrics, choose Create project → Survey → From a file and upload the .qsf.
      Responses are then stored in your own institution's account.
    
#### Identifying participants with tokens
To avoid asking for names or emails inside the survey, each participant receives a personalised link containing a pseudonymous token. <br>Tokens have the form SITE-XXXXXXXX (e.g.: https://<your-survey-link>?token=GVA-7KQ2M9TX). <br>The site prefix guarantees that two sites can never generate the same token, even when they run the script independently.

    1. Set up the survey (once). In Qualtrics, open Survey flow, add an Embedded data element at the very top, 
    and create a field named token (exactly that, lowercase). Qualtrics will then record the token from the link with every response.
    
    2. List your participants. Create a file emails.csv with one column named email.
    
    3. Generate the links. Download make_survey_links.R, set site_code and base_url at the top of the script, 
    and run it from the folder containing emails.csv. It writes id_table.csv (email, token, link). 
    
    4. Send each participant their own link.
    
    5. Adding participants later: add them to emails.csv and run the script again. 
    Existing participants keep their token; only new people get a new one.

## Modality-specific screening

### MRI check

Ask the participant whether any of the following apply, and if **yes**, record the
**location**, **type**, and **whether it can be removed**. Any **yes** is reviewed by your
site's MR safety staff before the participant is scheduled.

- **Claustrophobia:** *"Are you claustrophobic?"* Ask whether the participant experiences
  claustrophobia and document their response during screening. If they report
  claustrophobia severe enough to prevent MRI completion, mark them ineligible for the study.
- Cardiac pacemaker or implantable cardioverter-defibrillator (ICD)
- Aneurysm clip, heart valve, or vascular stent, coil or filter
- Cochlear implant or implanted hearing aid
- Neurostimulation system or spinal cord stimulator
- Insulin pump or other implanted medication-delivery device
- Any other electronic, magnetically activated or implanted device
- Metal fragments or foreign bodies, especially in or near the eyes (for example from metalworking)
- Previous surgery, including joint replacements, pins, plates or screws
- Artificial limb or prosthesis of any kind
- Dental braces, permanent retainers, or other non-removable dental work
- Tattoos, permanent makeup, or piercings that cannot be removed
- Transdermal medication patch
- Intrauterine device (IUD)
- Removable hearing aid
- Current pregnancy, confirmed or suspected
- Body size: can the participant lie comfortably in the scanner bore and head coil?

### MEG compatibility

Ask the participant to specify whether they have any of the following devices—and if **yes**, record the **location**, **type**, and **whether it can be removed**:

- Aneurysm clip
- Cardiac pacemaker
- Implantable cardioverter-defibrillator (ICD)
- Electronic implant or device
- Magnetically activated implant or device
- Neurostimulation system
- Spinal cord stimulator
- Cochlear implant or implanted hearing aid
- Removable hearing aid
- Insulin pump
- Implanted medication-delivery device
- Transdermal medication patch
- Artificial limb or prosthesis of any kind
- Intrauterine device (IUD)
- Metallic fragment or foreign body
- Tattoos, piercings, or permanent makeup
- Other implants

### Eye-tracking check

The eyetracker uses infrared illumination to detect the pupil center and the corneal
reflection (CR). Certain features can disrupt this detection:

- **Corrective eyewear:** *"Do you wear glasses? If yes, are you able to wear contact
  lenses?"* Standard glasses cause severe reflections and cannot be worn inside the head
  coil. Participants must either use MR-compatible prescription lenses, contact lenses, or have visual acuity
  sharp enough to read the display without correction.
- **Mascara and eye makeup:** request that participants arrive without eye makeup. Mascara,
  especially lengthening or volumizing types, can be interpreted by the camera as part of the
  pupil or create false shadows.

## Recruitment and scheduling procedures

*TBD — add site recruitment channels, participant contact/consent workflow, and session scheduling notes as needed.*

