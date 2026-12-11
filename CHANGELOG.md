# Life HQ phone app – changelog

Newest first. The version shows in Life HQ › Settings › Version (APP_VERSION in app.js, also version.json) and in the service worker cache name (sw.js).
Older releases (v21–v88) are listed in Drive › _LIFE HQ › History › Life HQ history.

## v105 · 11 Dec 2026 (Claude)
- Back to Today by itself (Ru: the e-ink tablet “wasn't automatically on today when I woke up”): after 30 minutes without a tap, after 30 minutes in the background, after the device has slept, and when the day rolls over at 00:40, the app shows Today on today's date. Before, it stayed on whatever tab was last used (e.g. Log after a night check-in), and a day picked with ‹ › never went back to today. Not while a log window is open or something is typed.

## v104 · 11 Dec 2026 (Claude)
- Medication preselects what's usually due (Ru: “every morning I'm taking the same pills… a mechanism to automatically select those”), from Log settings › Per day alone:
  - before 17:00, every daily medicine not yet logged today (your morning pills);
  - otherwise from 11:00 to 18:00, the default supplements if they aren't logged yet;
  - from 18:00 and overnight, the second dose of anything taken twice a day.
  A once-a-day medicine is never preselected late, so a missed morning pill isn't suggested at night. A line says what was selected, with Clear.
- Health › Medication: a row of buttons, one per medicine, opens “What it seems to do” directly (the 8 Nov question: opening it from inside each calendar felt clunky).
- Life HQ › health tracker › Log settings (no code): Pregabalin is twice a day (shows 1/2 after the morning dose); order Duloxetine, Omeprazole, Elvanse, Pregabalin, Supplements, Probiotic, Co-codamol, Paracetamol; Celecoxib and Amitriptyline hidden from the Log tab (still in Health); Probiotic not counted as daily (not logged since 5 Dec).

## v103 · 7 Dec 2026 (Claude)
- Health › a medicine › What it seems to do (Ru: “I'd like to see information about poos as well… how do I differentiate more?”):
  - New rows: Poos: loose (type 5–7), in percentage points of that day's poos; Poos: average Bristol type; Poos: next day loose.
  - Each medicine's purpose and known side effects come from Log settings › MEDICATIONS K–L (Helps with / Watch for; receiver HealthLog v103). Those measures come first. Everything else sits under “Other measures · probably not from …” in grey, and a difference there is described as more likely something else (e.g. headache on probiotic days).
  - Older logs (before 8 Oct) are off by default; the chip still turns them on.
  - A medicine first logged a week or more after 8 Oct (duloxetine, pregabalin) counts the logged days from 8 Oct as days without, so it's no longer “none yet”. The text says it's a before / after comparison.
  - Amitriptyline no longer counts the older logs as days without (Ru took it from about June).
  - “Also different” names another medicine only when it was taken much more on one kind of day than the other (e.g. amitriptyline stopped just before duloxetine started), instead of every medicine taken most days.
- Log: the current trial now shows Duloxetine + pregabalin (Life HQ › Log settings › TRIALS, from 30 Nov). The amitriptyline taper block had ended on 25 Nov.

## v102 · 7 Dec 2026 (Claude) · ready for upload
- Today, cleaner (Ru: “cleaner and simpler and more satisfying”): only Refresh and Settings at the top (no Todoist or GPT icons); a short date (“Mon 7 Dec”) with faint arrows; no “Plan” heading or View switch at the top.
- Each step has a round tick (as in ChatGPT’s mock-up). Tapping the step opens its details: the task’s description, about how long today’s step is, Not today, and Log time for a project step. No minutes on the list itself, so a 5h30 project never shows as today’s job.
- Blocks show the plan’s title and a one-line subtitle (“This afternoon · Work and a little admin”). Calendar events sit between the blocks by time (e.g. 7pm Conversation with Mara after “Before 7pm”); past ones fade. Focus shows one step, “Then: …” and the next event.
- “If there’s time” and a small “Done today · n” fold (with Undo, or Bring back for steps moved off today). The plan’s optional items stay optional even past their deadline. The separate Deadlines list is gone (the plan or the fallback carries them).
- Footer: Tomorrow · All tasks · Focus view / Blocks view. All tasks opens below in place of the Todoist link.
- Voice changes to the day come from the phone or Mac: the new “Life HQ: rearrange” shortcut (receiver v102) has Claude rewrite the day’s plan; Today picks it up within five minutes, or straight away with Refresh. The old Siri inbox shortcut still just files a note.
- Without a plan, Today shows up to five P1–P3 tasks (deadlines first), no durations. With a plan, heads-up bullets are hidden (the plan carries the context); Ru’s own lines still show, without a box.
- Log › Food: the camera opens straight away; a picture button beside it opens the photo library (job 24). Log › Bowel: a Constipated button (25 Nov note), saved at the start of the note.

## v101 · 7 Dec 2026 (ChatGPT) · ready for upload
- Today opens in Blocks. View opens Focus for the next step, with optional work under If there’s time and a quiet Done today when used. Reuses the existing calendar, day notes and Todoist.
- The existing Claude daily-plan task can publish a dated structured plan in Dashboard Plans column B. An ordinary task can be completed in Todoist, and a project step can log minutes or finish independently. Step state, deferrals and view preference are per device. Missing plans fall back to current tasks.
- Removed Today’s inbox composer and duplicate history. Log keeps inbox capture and recovers pending entries. Tomorrow is opened on demand.
- Log loads health data only where needed and coalesces simultaneous config requests. Removed hard-coded fallback medicines and suppressed incomplete sleep questions until that health day’s data arrives. The bedtime prompt has I don’t know and Undo.
- The matching private dashboard library filters calendars to Ru's primary, Ru and Deadlines, deduplicates accepted events and keeps open Todoist deadlines visible in Today. Use both library files together. The receiver needs only the new library version.
- Tested with synthetic records for planning, progress, completion, date browsing data, deadlines and shared-calendar exclusion. Production deployment and paired-device verification pending.

## v100 · 30 Nov 2026 (Claude)
- Settings moved to the shared Life HQ settings page (plumpavo59.github.io/life-hq/settings.html). The cog on each tab opens it; its back arrow returns to the tab.
- One theme for every Life HQ page: Auto, Paper, Night or E-ink, saved as lhq.theme. A device's old Light/Dark/Match choice carries over (Light → Paper, Dark → Night).
- Tabs on this device, Opens on, the Health share link, alerts, devices and suggestions are all on that page. Connecting a device happens on the Life HQ home (approval or setup code).
- Removed from the app: its own settings screen, the setup-code pairing form and Test celebration.
- New version.json so Life HQ › Settings can check for a newer Dashboard.

## v99 · 30 Nov 2026 (Claude)
- The LIFE HQ label at the top of each tab now goes back to the Life HQ home page (plumpavo59.github.io/life-hq/). Share mode is unchanged.

## v98 · 30 Nov 2026 (Claude)
- Links can open a tab directly: add #tab=today, ahead, sort, money, trends (Health) or log to the app address. Used by the new Life HQ home and its home-screen shortcuts. A hidden tab still won't open.
- Pairs with receiver Api.gs v98 (approve new devices from Life HQ › Devices). The app works with either receiver version.

## v97 · 30 Nov 2026 (ChatGPT)
- The Dashboard’s Sort tab links to the current Sort deployment in the same browser tab. It shows the last published counts and their timestamp, with a manual refresh.
- Questions and inbox questions are answered in Sort. Removed the duplicate Quick Questions controls from the Dashboard.
- Includes the check-in and sleep changes from v96. No receiver update required.

## v96 · 30 Nov 2026 (ChatGPT)
- Check-ins with a selected time ask whether you were in bed or up at that time. The recorded date and time now drive the check-in period and watch list.
- The check-in loads the watch questions from Log settings again, including short medication-trial questions. Watch answers save with a symptom rating.
- Sleep patterns show separate averages for getting into bed, falling asleep, waking, getting out of bed and time to get up. Hours asleep is labelled separately.

## v95 · 24 Nov 2026 (ChatGPT)
- Health comparisons: keep highlighted medication and activity results in their table columns. Keep arrows with values, and stack medication sample counts below the change.
- Log and other views: notices have a translucent background and let taps through. Passive notices move to the top; Undo stays in its usual place and remains tappable.

## v94 · 20 Nov 2026 (Claude)
- Log tab: the sleep and stress pills are replaced by plain "to log now" rows that only appear when due and vanish once done: in the morning bedtime and getting-up if missing; "How did you sleep?" until 19:30 if not rated; "How stressful was today?" from 19:30; "Going to bed?" from 21:00.
- "Already rated" now comes from the tracker's own day data, so a rating made in the morning check-in (or by a chat) counts; no more blank "rate" prompt in the evening.
- Opening the Log tab loads the health data if it's more than a minute old.

## v93 · 20 Nov 2026 (Claude)
- Today is calmer (Ru: too much text, can't see what's important): calendar events only (no suggested schedule); the notes box keeps Ru's own lines and at most two heads-up bullets; tasks as **Priority** (P1) and **Important** (P2, P3), everything else folded under **Other tasks (n)**; a **Tomorrow** list with tomorrow's events and P1–P3 tasks.
- New **Sort** tab: Sort's summary (opens Sort) and the Quick questions, moved off Today.
- Faster start: the heavy health data waits a few seconds when the app opens on Today, Ahead, Sort or Money; the "Tomorrow's plan is ready" check is gone.

## v92 · 20 Nov 2026 (Claude)
- Check-in: one **In bed / Up** switch instead of Wake / Day / Bed (Ru: "I check in either in bed or out of bed"). It guesses from the sleep taps and the time; the tracker's Period is worked out from it as before (in bed before getting up = Wake, in bed later = Bed, up = by the clock).
- Sleep quality, sleep disturbed, the on-waking buttons and ring-off times left the check-in: they're a **Last night › Sleep** button, any time of the day until rated.
- Stress left the check-in: **Tonight › Stress today**, from 19:30 until logged.
- Into bed: **With Mara** button beside Home / Mara's / Other (Dashboard job 22), remembered for one night like the place.
- Needs receiver HealthLog v92 to remember across devices what's already rated (works locally without it).

## v91 · 20 Nov 2026 (Claude)
- Today: an **Upkeep** line from Ru - Sort's summary (Life HQ › Sort!C1): how much is waiting today, about how long, and how much to clear out. Tap opens Sort. Hidden until the receiver has Api.gs v91 ("upkeep" action).

## v90 · 18 Nov 2026 (Claude Code on the Mac; pushed 20 Nov)
- "Then" shows at most 5 tasks; the rest wait under "If there's time" as "Also due".

## v89 · 18 Nov 2026 (Claude Code on the Mac; pushed 20 Nov)
- Quick questions card on Today (up to 3, one tap answers go to the inbox). Needs receiver v89.
- Sleep quality asked on the first check-in of the day, whatever its period.
- Medicine order, "kept off the Log tab" and the check-in watch list come from the tracker's Log settings, so no medicine names live in this public code.
