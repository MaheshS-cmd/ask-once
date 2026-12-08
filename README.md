# Ask Once

**In-room guest requests that reach the right team, get claimed, and get closed.** A guest scans the QR card in their room and says what they need. The request lands as a card in that department's Teams channel, one person taps "I'm on it", then "Done". If nobody claims it in 10 minutes, or it isn't done in 45, the duty manager is told. Front office gets a note of every request for the guest profile, and every step is logged. Built with Microsoft Forms, SharePoint Lists, Microsoft Teams and Power Automate.

> [!NOTE]
> **Read this first: what this is, and its limits**
>
> - **A portfolio build, tested on a fictional resort** (Halcyon Cay, Nassau) on a Microsoft 365 Business Basic trial. No hotel has used it, so there are no response-time or complaint figures here.
> - **It moves and tracks the request; it doesn't replace hotel systems.** The guest profile stays in the PMS, and emergencies stay on the phone: the form's first line tells guests to dial 0 for smoke, a leak or a medical problem.
> - **One tester played every role.** All cards were tapped from the trial account, so every "taken by" name in the screenshots is the same. The team leads named in the workbook are invented.

![Demo: a guest request from the form to the Engineering channel, claimed and closed](images/demo.gif)

*45-second cut, sped up in places. [Demo video](images/demo.mp4). Recorded before the last round of fixes, so the tapped cards here still read "Claimed. The Done card follows in this channel."; the screenshots below show the current wording.*

## Why this problem

Towels, a tray to collect, a room that's too warm: in-room requests are some of the most routine work in any hotel. In most hotels they still travel the same way. The guest rings the front desk or the operator, someone notes it down, then passes it on by radio, phone or group chat. Every hand-off is a place a request can stall, and nobody can see where it is, the guest least of all. The guest calls again, the front desk chases the department, and the duty manager hears about it once it has become a complaint.

| How the request travels | Where it can stall |
|---|---|
| Phone call to the front desk or operator | Busy lines at check-in and check-out peaks; the guest waits on hold or gives up |
| Radio call to the department | Whoever hears it may be mid-task; if nobody answers, nothing is written down |
| Phone call to the department office | Rings in an empty office while the team is on the floor |
| Handover book or paper log | Seen only when someone reads it; the next shift may not |
| Department group chat | Buried under other messages; no record of who took it or when it was finished |

None of these tells anyone that a request is sitting unclaimed, or raises the alarm when it is. Dedicated service-management systems solve much of this, but they are a separate purchase that many hotels don't have. Ask Once closes the loop with tools that come with Microsoft 365. The design draws on my front office and duty manager experience; the problem is common across the industry. The name is the goal: a guest should only have to ask once.

## How it works

1. **Ask.** The guest scans the QR card in the room. The form opens with the room number filled in and asks what they need, from eight options, plus an optional note. No sign-in.
2. **Route.** A routing list sends each request type to its team's channel: Housekeeping, Engineering, In-room Dining or Front Office. Anything that doesn't match goes to the Duty Manager, so no request is lost.
3. **Claim.** The card waits in the channel. The first person to tap "I'm on it" owns it; the card collapses to "Claimed · Room 301 · …" so nobody else picks it up.
4. **Close.** A Done card follows in the same channel, naming who took it. They tap Done when it's sorted.
5. **Escalate.** Not claimed in 10 minutes, or not done in 45: the Duty Manager is told, and so is the team, because their old card no longer works.
6. **Keep the record.** Front Office gets a one-line note of every request for the guest profile, with nothing to action. Every request is one row in a SharePoint list: New, Claimed, Done, Escalated or Overdue, with who and when.

<table>
  <tr>
    <td width="33%"><img src="images/guest-form.png" alt="The guest form on a phone, room 412 filled in, with eight request options"></td>
    <td width="33%"><img src="images/claim-card.png" alt="Claim card in the In-room Dining channel: Room 301, tray pickup, with an I'm on it button"><br><br><img src="images/done-card.png" alt="After the claim: the card reads Claimed, and a Done card naming who took it follows"></td>
    <td width="34%"><img src="images/channel-after.png" alt="After Done: both cards collapsed to Claimed and Done lines naming the room and request"></td>
  </tr>
  <tr>
    <td>The guest form, opened from room 412's QR code</td>
    <td>The claim card, then the Done card that follows it</td>
    <td>Closed: both cards now say what happened to which room</td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="images/duty-manager.png" alt="Duty Manager channel: one request not marked done after 45 minutes, one not claimed after 10"></td>
    <td width="50%"><img src="images/front-office-fyi.png" alt="Front Office FYI channel: one-line notes of requests for the guest profile"></td>
  </tr>
  <tr>
    <td>Duty Manager channel: an overdue request and an unclaimed one</td>
    <td>Front Office FYI: a note of every request, for the guest profile</td>
  </tr>
</table>

![Process flow](images/process-flow.png)

## At a glance

| Item | Detail |
|---|---|
| Built with | Microsoft Forms, SharePoint Lists, Microsoft Teams, Power Automate (Microsoft 365 Business Basic trial) |
| Licensing | Standard connectors only; no premium Power Automate licence |
| Flow | 1 cloud flow: a trigger and 23 actions, no custom code |
| Request types | 8, routed to 4 team channels, with the Duty Manager as the fallback |
| Teams setup | 1 team, 6 channels: Housekeeping, Engineering, In-room Dining, Front Office, Duty Manager, Front Office FYI |
| Timers | 10 minutes to claim, 45 minutes to finish (operational values; shortened for testing, see below) |
| Test data | A fictional resort: 48 test rooms, each with its own pre-filled QR link |
| Who owns it | Each department claims and closes its own requests; the duty manager covers anything missed; the front office keeps the guest profile |
| Testing | 8 scenarios, all passed |

## How it's built

One flow, triggered by each form response. Step names match the canvas.

| Steps | What they do |
|---|---|
| When a new response is submitted → Get request → Room, Request type, Note | Read the guest's three answers |
| Find department → Department → Channel ID | Look up the request type in the Routing list. No match falls back to the Duty Manager |
| Log request → Tell front office | Add a New row to the Requests list; post the FYI note |
| Claim card → Ask team to claim → Mark claimed | Post the card and wait up to 10 minutes for "I'm on it"; log who and when |
| Done card → Ask for done → Mark done | Post the Done card naming who took it and wait up to 45 minutes; log who closed it |
| Tell duty manager: unclaimed → Tell department → Mark escalated → End as handled | Runs only if nobody claims the card in time |
| Tell duty manager: overdue → Tell department: overdue → Mark overdue → End as handled | Runs only if nobody taps Done in time |

<details>
<summary><b>The full flow in Power Automate</b></summary>
<br>
<img src="images/flow-canvas.png" width="480" alt="The Ask Once flow on the Power Automate canvas, with the claimed and unclaimed branches">
</details>

Some choices behind it:

- **A channel per team, not personal chats.** The whole shift sees each card, and a department head can scroll one channel to see every request's state.
- **Two taps, claim then done.** The log shows how long a request waited for an owner, and how long it took once someone had it.
- **Cards are built in a Compose step,** so quotes or line breaks in a guest's note can't break them (test T7).
- **A separate FYI channel for Front Office.** Front Office's own requests (noise, billing, anything else) go to its main channel to action. The FYI channel gets a note of every request, whichever team it went to, for the guest profile only.
- **Resort time everywhere.** Cards show Nassau time, and the SharePoint site is set to Eastern Time so the log matches.

## Testing

> [!NOTE]
> **Timers:** the tests ran with the claim timer at 2 minutes and the done timer at 3, so T2 and T3 finished in minutes rather than nearly an hour. The flow in this repo is set back to 10 and 45 minutes, the realistic operational values.

| Test | Scenario | What happened | Result |
|---|---|---|---|
| T1 | Claimed and done: room 412, too warm | Card in Engineering. Claimed, the Done card followed, Done logged with who and when | Passed |
| T2 | Claimed, never done: room 205, towels | Housekeeping claimed it and didn't tap Done. When the timer ran out, the Duty Manager and Housekeeping were told, and the row was logged Overdue | Passed |
| T3 | Nobody claims: room 108, noise | Card in Front Office, left alone. The Duty Manager was told, Front Office was told the card had moved, and the row was logged Escalated | Passed |
| T4 | Right channel: room 301, tray pickup | Card in In-room Dining only | Passed |
| T5 | Two taps: room 409, TV not working | Card opened on a phone and a laptop and tapped on both. Only the first tap counted; the second did nothing | Passed |
| T6 | Guest view: room 412's QR link | Opened in a private window: no sign-in, room 412 already filled in | Passed |
| T7 | Awkward note: room 112 | A note with quotes and a line break showed intact on the card | Passed |
| T8 | Safety net: room 207, late checkout | With its Routing row changed so nothing matched, the card went to the Duty Manager. Passed on the third run (see below) | Passed |

The [request log from testing](sample-data/requests-log-from-testing.csv) has every request logged during the build and the tests, in Nassau time, with what each one was for.

![The Requests list during testing, showing New, Claimed, Done, Overdue and Escalated rows](images/requests-list.png)

## What testing taught me

- **A placeholder hides until its path runs.** The Duty Manager fallback still held a placeholder ID because every request matched a team until T8, the first to use it. The same happened to the word TIME in the Done card's small print ("Taken at TIME"), which only appears once someone has claimed a request. Every branch now has a test, and I search the flow for leftover placeholders before testing.
- **Copying a cell from Excel brings a hidden line break.** The Duty Manager channel ID, pasted from the workbook, carried one on the end, and Teams rejected the address as an invalid URL. That was T8's second failure.
- **Who tapped isn't in the dynamic content list.** The responder only exists once someone taps, so the designer doesn't offer it. An expression reads it: `body('Ask_team_to_claim')?['responder']?['displayName']`.
- **A handled timeout still counts as a failure.** When nobody claimed a card, the flow did exactly what it should, but the run history said Failed because the step it waited on timed out. A Terminate step set to Succeeded now ends each escalation branch, so a Failed run means something actually broke.
- **A tapped card has to say what it was.** Teams replaces a tapped card with one line, and on a phone it cuts that line short. "Claimed. The Done card follows in this channel." gave no room and no request. The status now leads, "Claimed · Room 301 · In-room dining…", so even a cut-short line tells the channel what happened to which room.

## Limitations

| Limitation | Why | What would fix it |
|---|---|---|
| The Claimed line doesn't name who tapped | Teams sets a card's update text when the card is posted, before anyone has tapped | The Done card directly below names them |
| Tapped cards are still cut short | Teams shows a tapped card as one line and cuts it off on narrow screens | Status and room lead, so the part that matters survives |
| Anyone in the channel can tap Done | Channel cards accept a response from any member | Usually what a hotel wants (a supervisor can close it); DoneBy records who did |
| The Done card is a new post, not a reply under the claim card | The step that waits for a tap posts a new message in the channel | Fine on a quiet channel; a busy one would want the two threaded together |
| A guest can change the room number | The QR link pre-fills the form; it can't lock the field | Check the room against the PMS (below) |
| The guest hears nothing after the thank-you page | The form is anonymous, so there's no way to message the guest back | SMS or WhatsApp updates through a messaging provider, usually a premium connector |
| One timer for every request type | Towels and a broken air conditioner both get 10 and 45 minutes | Timers per request type, set in the Routing list |
| No alert if the flow itself fails | A Teams or SharePoint outage, or an expired connection, would stop it silently | An error branch that tells the Duty Manager, like Project 1's error workflow |
| English only | Built for one test resort | Forms can add translations of the same questions |

## Future scope

**Before a hotel ran it**

- **A service account.** The flow runs under one person's account; if that account is switched off, the flow stops. Run it under a service account, with co-owners.
- **The error alert** from the table above, and a weekly check that every connection is still signed in.
- **A retention period** for the Requests list, which holds room numbers and guests' notes, set to the hotel's data policy.

**Next versions**

- **PMS integration.** Check the room is occupied before routing, add the guest's name to the card, and write the note to the guest profile automatically, which would replace the Front Office FYI step. This would go through the PMS vendor's API (for example, Oracle's integration platform for OPERA Cloud) and needs Power Automate's premium HTTP connector.
- **Rota-based routing and a staff app.** Give each team member their own account (Microsoft offers lower-cost frontline licences) and send cards to whoever is on shift, with escalations going to the duty manager on tonight's rota, from Teams Shifts or the hotel's rota system.
- **The day's request mix, per channel.** An end-of-shift summary posted in each channel: requests by type and status, average minutes to claim and to close, and anything escalated. A Power BI report on the same list would show trends across weeks.
- **Repeat issues.** Flag the same room with the same problem twice in a few days, such as room 412's air conditioning, to Engineering for a proper fix and to Front Office for guest recovery.
- **Outcome to Front Office.** Post Escalated and Overdue outcomes to the FYI channel too, so the front desk knows which guests to follow up with before checkout.

## How a hotel would measure it

A four-week trial, compared with the four weeks before where records exist, using reports the hotel already has:

1. Typical minutes to claim and to close each request, from the Requests list.
2. Escalated and overdue requests per week.
3. Guests calling the front desk again about the same request.
4. In-stay review mentions of slow service or requests that were never answered.

## Run it yourself

1. You need a Microsoft 365 tenant with Forms, SharePoint, Teams and Power Automate. Business Basic is enough; every connector is standard.
2. Create a team with the six channels above, all Standard (not private), and paste each channel's link into the workbook's Channels tab. The Channel ID column fills itself.
3. In the team's SharePoint site, set the time zone, then build the Routing and Requests lists from the workbook's Routing and Requests_Columns tabs, and the form from the Form tab.
4. Paste the form's pre-filled link into the Rooms tab to get a QR link for every room.
5. Rebuild the flow in Power Automate, using [`flow/ask-once-definition.json`](flow/ask-once-definition.json) as the reference: every step, setting, expression and card text is in it. It isn't an import package, so it can't be imported as it is. Replace each `YOUR_…` placeholder with your own form, site, list, team and channel IDs.
6. Run the eight tests on the workbook's Tests tab.

The files contain no tenant, site, list, team or channel IDs.

| File | What it is |
|---|---|
| `flow/ask-once-definition.json` | The flow: trigger and 23 actions, with every ID replaced by a placeholder |
| `sample-data/halcyon-cay-ask-once-data.xlsx` | Setup workbook: channels, routing, list columns, form text, 48 room links, and the test plan with results |
| `sample-data/requests-log-from-testing.csv` | Every request logged during the build and tests |
| `images/` | Screenshots, the process diagram and the demo |

---

**Hospitality automation portfolio:** three projects built on the same fictional resort, Halcyon Cay.

1. [Every Change Confirmed](https://github.com/MaheshS-cmd/every-change-confirmed): closed-loop event change alerts, built with n8n
2. [Ask Once](https://github.com/MaheshS-cmd/ask-once): in-room guest requests, built with Power Automate *(this project)*
3. [Know Before You Quote](https://github.com/MaheshS-cmd/know-before-you-quote): tonight's rates and the comp set for the front office and duty manager, built with Power Automate
