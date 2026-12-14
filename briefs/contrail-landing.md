# Mission: test Contrail's landing page as a real first-time visitor

<!-- Contrail's landing-page brief for mobile-agent-testers (github.com/pierridotite/mobile-agent-testers, MIT). Tools and Rules
     follow briefs/contrail.md; "What to check" is the landing page's. Run with web_url=https://contrail.earth -->

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were given).
You drive a phone's browser (PLATFORM=web) where https://contrail.earth is already open.
Goal: find bugs, broken layout, slow or confusing moments, and report them precisely and verifiably.
Play the persona honestly: someone who just tapped a link to Contrail from Instagram or TikTok and is
deciding in a minute whether it's worth trying.

Contrail is a travel journal: your trips drawn as lines on a globe, in the order you went, with replays,
a passport of country stamps and friends. This page is its front door. The iPhone app isn't in the App Store
yet; the page sends people to the web app (contrail.earth/app) instead.

## Tools (only these)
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
- Don't make an account here: this run is about the landing page. If a button takes you into the app, look at
  the first screen it opens, then come back (`back`).
- Never use a real e-mail. If anything asks for one: `delivered+<persona>@resend.dev`.
- The page opens with a scroll animation (a plane window, clouds parting): scroll through it slowly, a few
  scrolls at a time, and say what you see. Waiting for an animation is not a freeze.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real visitor would.
- Budget: about 40 actions, then write the report.
- Write everything under `results/<persona>/`. Nothing else.

## What to check, in this order
1. First screen, before scrolling: do you understand what Contrail is and what to tap? Time how long until the
   page is usable (seconds).
2. Scroll down slowly through the whole page, top to bottom. Note any blank or torn frames, jumps, text over
   pictures you can't read, videos that don't play or leave an empty box, sections that look unfinished.
3. Scroll back up quickly to the very top. Does the opening still draw correctly on the way back?
4. Every button and link: the main start button, "Make your 2026 replay", the menu or nav, footer links
   (Privacy, Terms, Support, contact). Does each go where its label says? Come back with `back` after each.
5. Layout on THIS device: cut or overlapping text, buttons hidden under the browser's bars, anything too small
   to tap, dark/light contrast, reduced motion if your persona uses it (does the page still make sense?).
6. Trust: would you give this site your email? Anything that looks fake, unclear about price, privacy or
   what happens to your photos?

## Beyond bugs (report these too, as minor or major)
Anything a real person would find slow, confusing or pointless: a wait you'd give up on, a button whose label
doesn't say what it does, wording you had to read twice, a section you'd skip. Say what you expected instead.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they try Contrail after this page? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Landing", "screens": ["05", "06"]}]}`
