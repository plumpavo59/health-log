# Life HQ phone app

Two Home Screen icons, one app:

- **Health log** — https://plumpavo59.github.io/health-log/ (opens on the Log tab: check-ins, Flare, quick-log sheets for meds, bowel, food and activity, a one-line inbox)
- **Today** — https://plumpavo59.github.io/health-log/today/ (the Life Dashboard: day plan, calendar, tasks, inbox, money)

Tabs: Today · Ahead · Money · Health (symptom calendar vs your usual, flares, activity, stomach, sleep) · Log.

Both talk only to the private **Ru - Inbox Receiver** Apps Script. Each icon is paired once with a
setup code (run `pairNewDevice` in that script). No personal data is stored in this repository.
Settings (gear icon) opens the shared Life HQ settings page (`/life-hq/settings.html`): theme (Auto, Paper, Night, E-ink, saved as `lhq.theme`), tabs on this device, devices, suggestions and version. Connect a device on the Life HQ home.
