# Course 5 Exercise: The Workshop Campaign as an Agent Loop

Dec 17, 2026. Course line: "You own the loop and the tools.
Claude owns the reasoning." Designed on Bia's real project:
AI 101 December Palm Desert workshop campaign.
State source: CAMPAIGN-HOME.md (Dec 16, 2026).

## The loop

**Observe** (tools: Gmail both accounts, calendar, campaign
home, tracker Doc)
- New replies in the seven Dec 1 venue threads (personal Gmail)
  and any new outreach threads (ai101forall@gmail.com).
- Palm Desert Library proposal status.
- Calendar: offered dates Dec 21, 22, 23, 28, 29, 30 still open?
- Days since last touch per venue.

**Decide** (reasoning, bounded by standing instructions)
- Classify each venue: replied-yes / replied-no / replied-maybe
  / silent / wrong person.
- Next action per venue: answer within one business day,
  follow up after 3 business days, new door type after a slam,
  thank-you and January ask after a timing decline.
- Sender per thread: existing threads stay personal Gmail,
  new outreach ai101forall@gmail.com. Confirm before every send.
- Gatekeeper lens: proposal handover language, never participant
  language; never call it "free"; $300 venue donation to
  American Wheelchair Mission; no insurance promised.

**Act** (tools: Gmail send, calendar holds, campaign home update)
- Drafts prepared copy-paste ready; sends only on Bia's "GO!"
  (email) — calls already carry campaign approval, Halley
  executes, unknown logged and left.
- Every send/reply/booking updates CAMPAIGN-HOME.md state and
  the tracker Doc same day. Files are the loop's memory;
  context is not.

**Stop reasons** (the part Bia owns)
- `booked`: 3–5 workshops confirmed on offered dates → loop
  shifts to confirmation/reminder mode.
- `declined`: venue says no → thank-you, January door left
  open, venue exits the loop. No re-pitching.
- `silent x2`: two follow-ups, no reply → venue parked,
  new door type instead of a third nudge.
- `window_closed`: Dec 31 passes → December loop ends;
  January campaign is a new loop with its own state.
- `needs_bia`: reply asks something only she can answer
  (dates, terms, in-person visit) → loop halts and flags
  immediately. This is a stop reason, not a failure.

## Human checkpoints
1. Every email send: Bia's "GO!" on exact text + sender.
2. Flyer v2: her verdict before it goes to any gatekeeper.
3. Any term change (donation, dates, insurance): her word only.
4. In-person doors (Trilogy, Desert Falls): she walks in;
   loop prepares the one-pager and logs the outcome.

## Failure modes and their guards
- Wrong sender splits a thread (happened Dec 9) → sender check
  is a decide-step gate, verified before act, every iteration.
- Voicemail gap: 11 voicemails, 0 messages left → email is the
  channel; calls only where a human gatekeeper is reachable,
  one voicemail + same-day email, no second cold call.
- Disclosure re-framing → Bia's ruling is standing instruction;
  loop does not re-litigate why calls failed.
- Context drift across iterations → state lives in
  CAMPAIGN-HOME.md, loaded first each run; the thread is
  disposable, the file is not.
- Over-nudging → silent x2 stop reason; a slammed door gets a
  new door type, never a louder knock.

## Managed vs owned
In Claude Platform terms this is a managed agent: Muse runs
the loop on its infrastructure (cron checks, Gmail connector,
subagents, this Project thread). Bia owns the loop definition:
tools allowed, stop reasons, checkpoints. The reasoning inside
each iteration is rented; the boundaries are hers. That is the
FDE deliverable: a loop a client can trust because a human owns
where it must halt.
