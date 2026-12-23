# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**The jury at powerlifting meets** is the primary user. Whoever sits nearest
operates Jury Replay, so any jury member may take over at any moment, without
training and without having used it that day. Many are 50 or older, and few
use video software otherwise. If it looks complicated, they won't trust it.

Their job is to look again at the lift that just ended and decide whether the
referees' decision stands. The meet doesn't wait for them: under IPF rules it
isn't put on hold for a video review. The review happens right after the
lift, while the bar is loaded and the next lift is prepared. Time spent
working out the software is time missing for the decision.

**The operator** is the secondary user: the person who sets up the video at
the meet, usually whoever runs the livestream. They know video tools, choose
the cameras before the session, and then leave the jury to it.

## Product Purpose

Jury Replay gives the jury its own instant replay of the last lift, from up to
four cameras that always show the same moment. The jury uses it

1. mainly to decide whether to overrule the referees,
2. to rule on protests,
3. to check the refereeing in general.

It succeeds when any jury member gets from "let me see that again" to a
confident decision before the next lift starts, without help.

## Positioning

The jury runs its own replay. Replay in live-production software is made for
a video operator; Jury Replay is made for the people who judge the lift, with
five buttons, a timeline and the mouse wheel. Recording never stops during a
review, so looking back never costs them the next lift.

It started as part of one livestream setup with vMix, which is why NDI came
first. It is meant to fit other meets as well, so it also takes cameras
connected to the computer, IP cameras and SRT, RTSP and RTMP streams.

## Operating Context

- **At the jury table:** one computer with one screen, a mouse and a
  keyboard. The jury screen fills the display.
- **The usual review:** Back (once or twice) to the start of the lift, slow
  motion if needed, Play, click a camera to enlarge it, then Live.
- **Timing:** most reviews start right after the lift. Protests and longer
  discussions can need the same lift again two to five minutes later.
- **Before the meet:** the operator chooses and names the cameras in the
  settings (behind a small gear, optionally with a PIN). Applying changes to
  cameras or the buffer restarts recording and loses the footage, so that
  belongs before the session.
- **The venue:** usually no internet, and often no chance to try the cameras
  in advance, so the app adapts to whatever arrives. Typical feeds are 1080p
  at about 30 fps. It has to run unattended for a whole meet day.

## Capabilities and Constraints

- **A native desktop app, not a website.** It runs on macOS 13 or later
  (Apple Silicon) and on 64-bit Windows, is written in Rust and drawn with
  egui. There is no HTML or CSS. `web` above is only the closest value
  Impeccable offers, so browser tools don't apply. Judge the interface in the
  running app (`cargo run --release -p app -- --windowed --synthetic`) or in
  the reference screenshots in `crates/app/tests/snapshots/`.
- **The jury screen** has the cameras (in a grid, or one enlarged), five
  buttons (Live, Back 5 s, Forward 5 s, Play/Pause, Slow motion), a timeline
  and a small gear for the settings. The mouse wheel steps through the
  footage frame by frame.
- **Fixed for the jury screen:** the wheel does nothing else, with or without
  a modifier key. Every function has one obvious control. No technical
  figures.
- **Left out on purpose:** marks, loops, reverse play, clip export, a choice
  of speeds on the jury screen, recording to disk, audio and any video
  output. Each would make the screen harder to use or isn't needed to judge a
  lift.
- **Footage is kept in memory only:** 10 to 600 seconds, three minutes by
  default. How much fits depends on the computer's memory: four 1080p cameras
  at 30 fps take about 7 GB at the default length, so a 16 GB computer.
- **English and German:** every text exists in both. A visible change updates
  `crates/app/src/i18n.rs` and both manuals together (`manual/README.md`).
  Use the app's own words: lift (Versuch), replay (Wiederholung), slow motion
  (Zeitlupe), buffer (Puffer), operator (Betreuung).
- **NDI's notice stays:** "NDI® is a registered trademark of Vizrt NDI AB",
  with a link to ndi.video, where sources are chosen and in the manuals. NDI
  requires it.

### Not decided

- **Keeping a lift for longer than three minutes.** A protest can need it up
  to five minutes later, and even a paused picture disappears once it is
  older than the buffer. Five minutes of four 1080p cameras at 30 fps take
  about 11 GB and a 24 GB computer. Whether to hold on to a lift under review
  instead is open.
- **Zooming into an enlarged camera:** only if juries ask for it.
- **A USB controller** with its own buttons or jog wheel: on hold until there
  is a device to test with.
- **Other sports:** the scope is powerlifting for now.

## Brand Commitments

- **Name and icon:** Jury Replay, `packaging/icons/`.
- **Independent, always.** Never name, show or hint at a national federation,
  an association or a meet organizer: not in the app, the manuals, the
  README, a website, screenshots, release notes or this file. This is a firm
  requirement. "IPF rules" may be named where the rules matter, never as an
  endorsement.
- **Voice:** short, plain sentences that say what is happening and what to
  do. Technical detail goes into the log, not on the screen. German app texts
  don't address the reader, with neither *Sie* nor *du* ("Zum Vergrößern
  anklicken").
- **Free software** under the MIT licence. The NDI library in the installers
  has its own licence.

## Evidence on Hand

- **Screenshots:** `manual/images/` (`-de` for German) and
  `crates/app/tests/snapshots/`. They show generated test cameras, not a real
  meet.
- **Manuals:** `manual/en.md` and `manual/de.md` describe every control,
  setting and message.
- **Tests:** automated UI tests and soak runs with generated cameras. The
  last soak run on CI passed on 2026-12-05.
- **Doesn't exist yet, so never invent it:** use at a real meet, feedback
  from a jury, footage of real lifts, testimonials, user numbers,
  endorsements. As of 2026-12-23 only the developer has used Jury Replay.

## Product Principles

1. **Faster than the next lift.** A review has to fit between two lifts.
   Fewer steps beat more options.
2. **Clear to whoever is nearest.** Someone who has never touched it gets it
   right the first time.
3. **No doubt about what is on screen.** Live or replay, which moment, which
   camera: a referees' decision may be overturned on it.
4. **The next lift is never missed.** Recording goes on during a review, Live
   is always one press away, and one failed camera never stops the others.
5. **Any source, same jury screen.** New cameras and setups may add settings
   for the operator, never controls for the jury.

## Accessibility & Inclusion

- With many jury members aged 50 or older, text, buttons and camera names
  must be easy to read and to hit. Live and replay are written out in words,
  not shown by colour alone.
- Every jury function works with the mouse alone, and all but the timeline
  work from the keyboard.
- Screen readers can't read the app: it is built without eframe's `accesskit`
  feature. The control names in the code only serve the UI tests.
- No formal standard (such as WCAG) has been set.
