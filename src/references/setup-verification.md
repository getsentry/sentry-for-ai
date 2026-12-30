# Verify (confirm a signal landed)

The shared loop-closer.
**Every** instrumentation task ends here.
It owns the entire “prove it works” step so no individual flow reimplements it.
**Do not tell the user to “go check your dashboard” and stop — confirm the event landed
via the MCP.**

This generalizes beyond first errors: adding a signal or standing up a monitor reuses it
to confirm spans / logs / metrics / cron check-ins land — adjust the trigger in step 2
and the query in step 3.

## Prerequisites

- The Sentry MCP server connected and authenticated.
  If not, use your knowledge of the harness you’re running in to suggest the appropriate
  way to authenticate the Sentry MCP first.
- The SDK (or the specific signal/config) was just instrumented or changed.

## Steps

### 1. Announce

> “Sentry is instrumented — now let’s get real instrumentation data flowing through it
> so we know it works.”

### 2. Produce the signal from the *real* running application

The point is to prove the **actual app’s** instrumentation works end to end — not that a
snippet can reach Sentry.
So exercise the real code path, not a standalone script:

- **Run the real application.** Boot it the way it actually runs — however the project
  is normally started (its dev/start script, the server, the worker).
  The error must travel through the SDK `init` the app really loads at startup, so we
  know that wiring is correct.
- **Trigger a genuine error through the app**, not a fabricated one:
  - **First error / error capture** → make the running app actually throw on a real path
    — hit an endpoint/handler/action that reaches a deliberate failure.
    **It is fine to add a temporary real trigger to the codebase** (e.g. a
    `/debug-sentry` route, a throw behind a one-off flag, an intentional bug in a
    handler you then exercise) and remove it after.
    Do **not** stand up an isolated script that calls `captureException` outside the app
    — that bypasses the very init you are verifying.
  - **Tracing** → drive a real traced request/operation through the app.
  - **Logging** → cause the app to emit a log at a captured level on a real path.
  - **Metrics** → exercise the code that emits the metric.
  - **Crons** → find a way to invoke the job so the cron instrumentation triggers (its
    check-in fires).
  - **Uptime** → nothing to trigger: after creating the monitor, wait for its first
    check and confirm it passed with `get_uptime_monitor_details`.

**Decide who boots the app — do not assume.** If you can tell how to start it, offer to
start it and trigger the path yourself.
If you can’t, let the user choose: they boot it, or they tell you how and you do it.

Keep the triggered event **identifiable** — e.g. a unique message like
`Sentry test error <timestamp>` — so you can find exactly it in the stream.

### 3. Confirm via the MCP

Poll for it:

- `search_events` — fastest “did anything arrive recently” check (counts/events).
  Its `period` accepts `^\d+[hdw]$`, minimum `1h`.
- `search_issues` — did a grouped issue appear for the error?
- `get_sentry_resource` (`resourceType: 'issue'`) — drill into the captured event to
  confirm the stack trace / payload / your unique marker.
  Identical to the catalog tool `get_issue_details`, but directly exposed.

Give ingestion a moment — events usually appear within ~30s. Poll a few times before
concluding; a transient 400 from `search_issues` is a query-rewrite artifact, not
“nothing landed” — retry.

For a log, trace or other signal, show the matching record and the fields that tie it to
the action you triggered.
For an error, **show the user what Sentry actually captured** — don’t just hand over a
link. The output’s `Description` field already reads `Type: value`, so quote it with the
`URL` before any cleanup or moving on:

> “Confirmed — your test error landed in Sentry end to end: <Description> <URL>”

Offer to open the issue in the user’s browser.
Then **offer to resolve the test issue as cleanup** — share the URL and let the user
open it before you change anything.

### 4. For errors, verify the stack trace is *usable*

Arrival isn’t the whole story.
The event may have landed with **minified** frames (JavaScript) or **unsymbolicated**
ones (native/mobile).
Nothing in the output labels this — judge it by the frames themselves: readable frames
carry a **source-context line** under them, while minified ones show single-char
function names and huge column numbers.
(Ignore the boilerplate note about first-party vs third-party code; it is printed even
for events with no stack trace at all.)
Say so plainly — readable stack traces need source maps (JS) or debug symbols
(native/mobile) — and treat it as not-yet-done rather than calling it complete.
[`debug-artifacts/index.md`](debug-artifacts/index.md) has the fix, per platform; note
that uploading artifacts now won’t repair *this* event on its own (native events can be
reprocessed, source maps can’t), so re-verify on a new one.

### 5. Check the finished app

Remove any temporary triggers you added, even if you couldn’t confirm delivery.
If you changed the app or its build configuration, check the code the user will keep
after your last edit.
Run the project’s normal production build locally, or its usual test or startup check if
it has no build step.
Check the result, fix any failures you introduced and rerun the check.
If a fix changes instrumentation, repeat verification and cleanup before the final
check. Report what you verified and what you couldn’t check.

### If the signal never arrived

If nothing lands within ~2 minutes of polling:

- Double-check the DSN, that `init` runs before the error, and that the app actually
  executed the triggering code.
- Check `search_events` for *any* recent event (wrong project?
  different environment?).
- **Keep debugging until you find why the data didn’t reach Sentry.** Don’t stop at
  pointing the user at their Issues dashboard and calling it done — work the DSN, `init`
  ordering, environment, and network path until the loop actually closes.

## What “done” looks like

You confirmed the specific signal via the MCP and showed the user what arrived.
For an error, include the message and issue URL and check that the stack is readable.
Any changes you made pass the project’s check.
