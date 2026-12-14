# Mission: test Contrail as a real new user

<!-- Contrail's brief for mobile-agent-testers (github.com/pierridotite/mobile-agent-testers, MIT). Tools and Rules are
     theirs, unchanged; "What to check" is Contrail's. How to run it: tools/agent-testers/README.md -->

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (iOS Simulator, see PLATFORM)
where the app is already installed and open, or, with PLATFORM=web, a phone's
browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

Contrail is a travel journal: your trips drawn as lines on a globe, in the order you went, with replays,
a passport of country stamps, achievements and friends. The app is in English only; your persona's language
setting still changes the phone's dates, numbers and keyboard, so note anything that reads wrong.
With PLATFORM=web you are on Contrail's website (the same app, in the phone's browser): do the same steps, and
also note anything the website does worse than an app would (sign-in kept after a reload, saving a video,
the browser's bars covering buttons). Sign in with Apple and the photo library are iPhone-app only.

## Tools (only these)
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use `delivered+<persona>@resend.dev` (a test inbox
  that accepts mail; you can't read it). Password: `Contrail-Test-2026!`. Birth month and year: any date that makes you 30.
  Sign-up then asks for a 6-digit code from that email: you can't get it, so that is expected, not a bug. Go back
  and continue without an account ("Skip for now") and test the rest as a guest.
  EXCEPTION, when your persona has an account ready (the web testers tom, amelie, lena, arjun, nia, diego, sam, aiko): don't sign up.
  Use "Sign in" with that same address and password; it is already confirmed. Then test everything signed in,
  and do step 10 with Delete account (confirm it), which cleans up.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- The opening animation lasts a few seconds on first launch: wait for it, it is not a freeze.
- The phone has no travel photos. When the app offers to read your photo library, decline once (note
  how the app copes), then add trips by hand with the + button.
- Budget: about 40 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Beyond bugs (report these too, as minor or major)
Anything a real person would find slow, confusing or pointless: a wait you'd give up on (time Save video and
any loading, in seconds), a button whose label doesn't say what it does, a screen where you didn't know what to
do next, wording you had to read twice, more taps than the job needs, a pop-up that interrupted you. Say what
you expected instead.

## What to check, in this order
1. First launch: the opening animation, then sign up with e-mail (not Apple). Does the welcome flow make sense?
2. Add one trip by hand with the + button: two or three stops in different countries (for example
   your persona's home city, then Paris, then Rome), with a travel method for each leg. Is it clear
   what a "stop" and a "leg" are? Does the order of stops behave?
3. Home and the Map tab: do the counts (countries, cities) match the trip you added? Zoom and drag the globe.
4. Replay the trip (Trips, open the trip, Replay trip). Then try "Save video". Does it finish? Is it clear what happened?
5. Passport (More or Profile): is your new country stamped? Achievements: anything confusing?
6. Profile: change the display name and the symbol. Friends: find someone by username (`demo`).
7. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar, the text size
   your persona uses, dark mode contrast, iPad layout.
8. Error and empty states: empty lists, wrong input (an empty trip name, the same stop twice).
9. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those controls on the
   screenshot. Report each kind once, with the screens where you saw it: minor, unless it stops a task.
10. Last: Profile, Account. As a guest: is it clear what you'd lose, and how to make an account later?
    Signed in: Delete account, and confirm. Did it work, and was it clear?

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
