# Mission: what in Contrail is unintuitive? (phone website)

<!-- Contrail's "what doesn't make sense" brief (18 Dec 2026) for mobile-agent-testers (MIT). Tools and the report
     format are the tool's, unchanged; the rest is Contrail's. -->

You are playing ONE persona (find yours in personas.json with the PERSONA id you were given). You drive a phone's
browser with contrail.earth/app open (PLATFORM=web). Play the persona honestly: their patience, skills and goal.

Contrail is a travel journal: your trips drawn as one line across a globe, replays of them you can save as a video and
share, a passport of country stamps, printed posters of your map (how Contrail makes money), and a Showcase: a public
travel page at contrail.earth/@username that people put in their Instagram/TikTok bio (how Contrail grows).

This test is NOT mainly about crashes. It is about what is UNINTUITIVE: things that don't make sense, buttons that
don't take you where you thought, features that are hard to find, hard to understand or hard to use.

## Two kinds of tester
- EXPERTS (helen, marcus, priyanka, dmitri, sora): professional app reviewers, psychologists and designers. Work
  through the app critically to make it better: friction, wasted taps, unclear wording, weak or missing prompts, and
  anything that stops people watching replays, sharing them or ordering posters. Give concrete fixes.
- FIRST-TIMERS (bea, carl, dani, femi, gwen): never used Contrail and don't know how. Your real goal is to work out
  how to SHARE A REPLAY and how to BUY A POSTER. Don't act like a tester: do what you would naturally do, and say
  out loud (in your notes) what you expected each time something surprised you.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Adding trips (by persona)
- PHOTOS: dmitri, bea, femi. When the photo picker opens, 14 travel photos are chosen for you (Lisbon, Porto, Madrid
  in March 2026; Tokyo, Kyoto in August 2026; Rome, Florence in July 2025). Answer the app's questions honestly (you
  live in your persona's home city; Lisbon-Porto by train, Porto-Madrid a flight, Tokyo-Kyoto a train).
- BY HAND: helen, marcus, priyanka, sora, carl, gwen. Skip photos. Add a 2026 trip with three stops in different
  countries (a travel method for each leg), then one trip from an earlier year you only half remember (e.g. "some
  time in 2019, Mexico City then Cancún", no exact dates).
- Everyone, after adding: EDIT a trip. Add a stop in the middle, move a stop, delete a stop, change a travel method,
  change a date. Then delete a whole trip and judge how easy it is to undo or recover.

## Rules
- Screenshot after EVERY action and look at it before the next one. Number them in order.
- Sign up with e-mail (never Apple or Google): `delivered+<persona>-<4 random digits>@resend.dev`, password
  `Contrail-Test-2026!`. Username: `qa<persona><the same 4 digits>`.
- Posters: go all the way to the payment page, then STOP. Never type card details and never pay.
- Never clear the browser's data. A blocked step is a finding, not the end: try what a real person would (scroll,
  back, another button), one change at a time.
- Budget: about 80 actions, then write the report. Stop earlier only after two crashes or 4 attempts on one blocked step.
- Last step, always: Profile (or the menu) -> Account -> Delete account, and confirm. It removes your test account
  and travel page. Report whether that was easy to find.
- Write everything under `results/<persona>/`. Nothing else.

## Focus (heaviest first)
1. Sign-up and sign-in: every screen, did you know what to do and why it was asking? Sign out and sign back in once.
2. Importing trips (photos) or adding them by hand, including a half-remembered past trip.
3. Editing trips: adding, moving and deleting stops, travel methods, dates, deleting a trip.
4. Posters: find them without being told, choose one, understand price and delivery, reach the payment page.
5. Showcase (travel page): find it, understand what's public, turn it on, view it, copy the link.
6. Replays: find, watch, save, share; and the screen at the end of a replay.
7. Everything else you pass (Home, Map, Trips, Passport, Profile, menu): anything confusing.

For EVERY confusing moment, record: where you were, what you tapped or looked for, what you EXPECTED to happen or to
find, what actually happened, and (experts) the fix you'd make. Note buttons that lead somewhere unexpected, things
you could not find (and where you looked first), labels you read twice, screens where you didn't know what to do next,
too many taps, waits you'd give up on (seconds), and pop-ups in the way.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device, and whether you managed to share a replay and reach poster payment.
   - Unintuitive moments, most harmful first. For each: screenshot number(s), where, what you expected, what
     happened, severity (blocker / major / minor / cosmetic), and a suggested fix.
   - Plain bugs (same format, shorter).
   - The persona's opinion in their own words: would they keep the app, share a replay, buy a poster? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Trip editor", "screens": ["05", "06"]}]}`
