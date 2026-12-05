# Email Reader — project agent addendum

Project-specific rules. The global rules live in
`~/.config/opencode/AGENTS.md`; read that first. Anything below only
adds to or overrides it.

## About this project

Alexa custom skill that reads and replies to Gmail by voice, for a
totally blind end user. Non-Android: the required debug-APK CI rules
from the global file do not apply; the analog is the
`mail-reader-bundle` artifact in `.github/workflows/ci.yml`, which
must stay green and must keep `if-no-files-found: error`.

## Plan and decisions (locked in 2026-11-09)

- Plan report:
  `/mnt/ls-share/opencode/reports/alexa-gmail-skill-plan-fleshed-out-2026-11-09.txt`
- Official name: `Email Reader` (manifest display name); primary
  invocation name: `email reader`; the old phrase `mail reader` was
  tested live 2026-11-12 and does NOT resolve (Amazon allows only
  one guaranteed invocation name; user accepted — teach only
  "ask email reader to ..."; a second alias skill was considered and
  declined as unnecessary)
- Google Cloud project: reuse VoiceGmail's project `359413552450`
- Linking design: direct Google account linking (plan section 7.1);
  section 7.2 fallback only if Phase 3 fails
- Phase order: proof of linking (Phase 3) before any feature work

## Phase checklist

- [x] Phase 0 — repository, scaffold, green CI
- [x] Phase 0 cont. — Amazon developer sign-in (ASK CLI profile
      `default`), skill created via SMAPI
- [x] Phase 0 cont. — Google Web credential created (Client ID below);
      Client Secret stored locally at
      `~/.config/alexa-mail-reader/google-client-secret` (mode 600,
      never in chat or repo)
- [x] Phase 2 — full interaction model + ASK SDK handler skeleton
      (model uploaded to SMAPI; 24 tests green)
- [x] Phase 3 — account linking proof complete (2026-11-11), plan
      section 7.1 direct Google linking confirmed working; no Echo —
      tested entirely in the Alexa app on the developer account
      - Account linking client set on development stage (AUTH_CODE → Google)
      - Skill enabled for development (enablement PUT 204)
      - Unlinked responses return LinkAccount card + plan wording
      - Linked detection uses `context.System.user.accessToken`
      - Dev skills do NOT appear in Alexa app search; path is
        More -> Skills & Games -> Your Skills -> Dev tab -> Email Reader
        -> ENABLE TO USE (same Amazon account as developer)
      - Local debug via `ask run` does NOT route traffic; fell back to
        ngrok HTTPS tunnel (Phase 6 Lambda is the permanent home later)
      - Local HTTP bridge: `local-server.js` on 127.0.0.1:8443 wraps
        the ASK handler (GET /health, POST invoke); logs intent name
        and response speech
      - ngrok free plan allows one endpoint; opencode's
        `ngrok-tunnel.service` must stay stopped while the alexa
        tunnel runs — it auto-started at boot on the 2026-11-11
        reboot and STOLE the pinned hostname, so it is now stopped
        AND disabled (re-enable with `systemctl --user enable
        ngrok-tunnel.service` only when the alexa tunnel is off);
        alexa tunnel config lives at
        `~/.config/ngrok/alexa-mail-reader.yml` (mode 600, home dir —
        NOT /tmp, which is wiped on reboot; format: `version: "2"`,
        top-level `authtoken`, tunnel key `hostname:` — ngrok
        3.39.7 rejects `version: "3"`/`domain:` for this setup);
        authtoken ROTATED 2026-11-12 via dashboard roll + one-time
        local paste form (port 18765) — the earlier chat-leaked value
        is dead; both config files (alexa + opencode) updated, tunnel
        verified live on the new token, form and all its files
        removed; SUPERSEDED 2026-11-14 — manifest now points at
        Lambda; ngrok-alexa.service + alexa-local-server stay up as
        fallback until the user's first live Lambda test passes,
        then retire both (stop+disable)
      - Ad-hoc `node local-server` / `ngrok` processes die when agent
        tool sessions recycle (ngrok got a stop signal 2026-11-11
        17:03; the next three user asks all failed with Amazon's
        "There was a problem with the requested skill response" — zero
        requests reached the server). Both now run as systemd user
        units: `alexa-local-server.service` (logs append to
        `/tmp/opencode/local-server.log`) and `ngrok-alexa.service`,
        both with `Restart=always` and enabled at login — restart via
        `systemctl --user`, not bare `node`/`ngrok`
      - Public URL `https://detail-online-exemplary.ngrok-free.dev`
        in SMAPI manifest with `sslCertificateType: Wildcard`
      - Account-linking scopes must be full Google URIs
        (`https://www.googleapis.com/auth/gmail.readonly`,
        `.../gmail.send`), not bare `gmail.readonly` — bare form gave
        Google `invalid_scope`
      - Google client secret stored at
        `~/.config/alexa-mail-reader/google-client-secret` (mode 600,
        not in repo) — needed for the Phase 4 token exchange
      - Linking succeeded; linked "Read my email" speaks correct
        handler speech in the Alexa app (verified in server log:
        `intent=ReadUnreadIntent linked=true` + correct SSML)
- [x] Phase 4 — reading mail (accepted 2026-11-12: every command
      verified live — list, summaries, chunked body with continue,
      jump to message N, next/previous, repeat, count, search by
      sender (confirmed live 2026-11-12), exit/quit, help, stop,
      reply/compose flow entry points, cross-session resume greeting;
      a 19-utterance simulator battery cross-checked against server
      logs — simulator one-shot mode is stricter than live Alexa+ for
      launch/read-it/stop phrasings, so the live log is the source
      of truth)
      - `src/gmail.js` — list/get via Gmail REST, Bearer token from
        `context.System.user.accessToken`, 4s timeout, one retry on
        5xx/429/network, typed `GmailError` with status (0 = network)
      - `src/text.js` — plain-text preferred, HTML fallback strip,
        quote/signature removal, 2,500-char chunks at sentence
        boundaries, attachment names
      - `src/speech.js` — XML escape, clip, relative time ("2 hours
        ago"), sender name, count text
      - Launch / "read my email" speak unread count + up to 5
        summaries (from, subject, relative time); list capped at 25
      - "read it" / "continue" read body chunks with continue/end
        prompts; at the end of a message, "read it"/"continue"
        restarts it (no dead-end loop — user report 2026-11-11);
        "read message N" jumps and reads; next/previous speak
        summaries; count and search-by-sender are live
      - 401 → reconnect speech + LinkAccount card; other Gmail errors
        → "could not reach your mail" fail-soft; session attributes
        never persist the access token
      - Spoken text is sanitized: URLs become their bare domain
        (never paths or query strings), emoji are stripped — request
        from user 2026-11-11 after real-mail testing
      - Business-email HTML extraction hardened (2026-11-12, user
        report: SoFi/Home Depot read as raw markup): entity decoding
        now covers numeric (decimal/hex) and named entities with
        unknown ones dropped, zero-width/format chars stripped,
        HTML comments (incl. Outlook conditional blocks) removed
        before and after decode, entity-encoded markup re-stripped
        in a 3-pass loop, and a broken plain-text part (CSS or
        escaped tags) falls back to the HTML part
      - Gmail link verified working live 2026-11-11 (launch speaks
        real unread list with relative times)
      - Skill ID checked on every request (`src/index.js` SKILL_ID)
      - Cross-session resume of reading position (2026-11-11): every
        response mirrors the position to
        `~/.config/alexa-mail-reader/positions.json` (mode 600, outside
        the repo; override with `POSITION_STORE_PATH`); a new session
        hydrates the saved list before dispatch; Launch speaks
        "Welcome back" with the saved message summary; the same
        greeting also fires on cold ask-entries (the launch-phrase
        block below makes ask the real entry point): cold "read it"
        says "Welcome back" then reads/continues the saved message,
        cold "how many unread" appends "You were last on: ... Say
        read it to continue"; "read my email" still refreshes from the
        top; "how many unread" never resets the place in the list
      - Launch phrases BLOCKED on this account (2026-11-11): "Alexa,
        open/launch/start mail reader" answers "Sorry, that is not
        supported on this device" — Alexa+ intercepts launch phrases
        for unpublished dev skills (known Amazon-side issue; verified
        our side healthy: SMAPI simulation invokes the skill fine,
        enablement/model/manifest intact, zero requests reach us during
        failures). Reliable entries are the ask forms: "Alexa, ask
        mail reader to read my email / read it / how many unread"
      - Progressive "Checking your mail" phrase deferred to Phase 6
      - 77 tests green (handler + gmail + text + speech + store)
      - Remaining Phase 4 loose end CLOSED 2026-11-12: alias phrase
        "mail reader" fails live (simulator resolved it, real Alexa+
        did not); primary "email reader" is the only phrase to teach
- [x] Phase 5 — reply and compose with confirmation (accepted
      2026-11-13: reply dictation + read-back + discard passed live;
      compose + phonetic address fix + real send to self passed live)
      - `gmail.sendMessage` POSTs base64url raw MIME (To/Subject/
        In-Reply-To/References with header newlines folded, optional
        threadId); same 4s timeout + one retry as all Gmail calls
      - Reply: builds a threaded draft from the open message (sender
        address parsed from the From header, Re: subject, Message-ID
        and threadId from the full fetch), then a
        `Dialog.ElicitSlot` on AddBodyIntent captures ONE bare
        dictated utterance (no "add" prefix needed right after
        "reply")
      - Compose: dialog now elicits recipient → subject (spells the
        address back letter by letter first; "say skip" leaves it
        blank) → then the same dictation elicitation
      - Read-back gate per plan 8.4/8.5: "To Maya at gmail dot com"
        (or the spelled address for compose) + subject + "You said:
        ..." + "Send it?" — "send it"/"yes" sends ("Sent to ..."),
        "no" discards ("Reply discarded."), "add ..." appends;
        8,000-char body cap, read-back clipped at 700 chars
      - Drafts live only in session attributes — never persisted to
        the position store (plan: losing an unsent draft on timeout
        is acceptable until Phase 7)
      - 103 tests green (Phase 5 set + phonetic fixes + contacts +
        Function URL envelope unwrap)
      - Phonetic address fixes ported from VoiceGmail
        `ContactMatcher.kt` (2026-11-13, user report: dcon2000 heard
        as decon2000): `src/fixes.js` applies the curated dcon-family
        rules, NATO-letter mapping and verbal punctuation ("at"/"dot")
        to the compose recipient only — generic letter-sound swaps
        were contact-match variants there and are deliberately NOT
        applied blind; the letter-by-letter read-back stays the
        safety net
      - Model push verified live: dialog intents ComposeIntent +
        AddBodyIntent, subject and dictation elicitation prompts
      - KNOWN PLATFORM QUIRK (2026-11-13): Alexa+ intermittently
        hijacks one-shot starts — even correct "ask email reader to
        ..." phrasings get answered by Alexa+ natively with ZERO
        requests reaching the skill (log-proven); replies also arrive
        as Fallback or die on the ~8s answer window. Reliable
        pattern: any skill command as door-opener, then all
        commands in-session; in-session dispatch is stable. No
        skill-side fix exists — Amazon routing only
      - ESCALATED QUIRK (2026-11-14 ~02:04 UTC): Alexa+ did not just
        answer canned — it **sent a real email through Amazon's
        native email feature** (headers: From alexa@alexa.amazon.com,
        "Sent from Alexa", subject "Alexa's response to your
        'Testing A.W.S.' request") during the user's compose test,
        with ZERO skill invocations at that time (CloudWatch: last
        request 02:03:51, email 02:04) — so the skill's confirm-
        before-send gate never had a chance to run; the gate itself
        is intact (only ConfirmSendIntent can call sendMessage).
        Consequence class = real outbound mail outside our gate.
        Durable fix candidate = PUBLISH the skill (private/dev
        skills draw the worst Alexa+ interference); needs privacy
        policy page first
      - LOCKOUT UPDATE (2026-11-14 08:10-08:23 CST): entry attempts
        after the incident reached ZERO skill requests (CloudWatch
        clean — logging was live, no [req] lines). Also note the
        steal landed within ~9s of the skill's last in-session
        response (8:03:51 PM CST skill hit, 8:04 PM native email) —
        i.e. NOT only one-shot entries: even the active-session
        confirmation was intercepted. "In-session = stable" from
        2026-11-13 no longer holds on 2026-11-14.
      - Contacts lookup pulled forward from Phase 7 (2026-11-13,
        user request): `src/people.js` searches Google otherContacts
        (the Gmail autocomplete pool, scope
        `contacts.other.readonly`) — compose accepts a NAME (best
        match resolved before the letter-by-letter read-back; no
        match re-elicits the recipient) and search-by-sender maps a
        name to `from:<address>`; `account-linking.json` in the repo
        is the source of truth for the linking config — the ask-cli
        `update-account-linking-info` gives a bare 400, use a direct
        PUT to `.../stages/development/accountLinkingClient` with the
        CLI access token from `~/.ask/cli_config` and the Google
        client secret from the local secret file (body nested under
        `accountLinkingRequest`, clientSecret required) — NEW SCOPE
        REQUIRES THE USER TO RE-LINK GOOGLE before contacts resolve
- [x] Phase 6 — hardening, log share endpoint, verbose toggle,
      deploy workflow (CLOSED 2026-12-05: plan section 14 acceptance
      met — deploy workflow verified repeatedly, log excerpt
      retrieved by the USER through the share endpoint, verbose
      default-on proven live; full block below)
      - DEPLOY WORKFLOW DONE (2026-11-14): skill now runs on **AWS
        Lambda** in account 160480076931 (new-style AWS signup,
        us-east-1); function `email-reader-skill` (nodejs22.x,
        handler `src/index.handler`, POSITION_STORE_PATH=/tmp),
        Function URL
        `https://daxqt3vkm3o4ozsej5fh3euno40tdqwt.lambda-url.us-east-1.on.aws/`
        (AuthType NONE + BOTH resource permissions:
        lambda:InvokeFunctionUrl AND lambda:InvokeFunction — the
        second is required or anonymous calls get 403);
        IAM user `email-reader-deploy` (keys in ~/.aws/credentials
        mode 600 + GitHub secrets AWS_ACCESS_KEY_ID /
        AWS_SECRET_ACCESS_KEY, never on a command line); CI has a
        `deploy` job (needs: test, main-only) that zips
        src+node_modules and runs update-function-code — verified
        green (run 43542001603); manifest endpoint points at the
        Function URL (sslCertificateType Wildcard); end-to-end
        verified via simulate-skill (linked Gmail read through
        Lambda) — AWS account was enrolled in an organization
        (owner 0929...2369, same user email) whose service control
        policies denied lambda/s3/apigateway/dynamodb until the
        user upgraded the account (Paid Plan, settings.aws.com —
        budget created for spend alert) and detached
        `ManagedAccountSecurityControlPolicy` +
        `AdvancedModeRegionRestrictionSecurityControlPolicy` from
        the org root (FullAWSAccess SCP/RCP kept attached)
      - Lambda Function URL events use **API Gateway payload v2**
        (real Alexa JSON arrives in `event.body` as a string) —
        `handler()` unwraps that envelope before dispatch; without
        it every request 502s with "reading 'type'" errors
      - `src/store.js` position file on Lambda lives at /tmp —
        survives warm invocations, resets on cold start (durable
        store = DynamoDB, future)
      - HARDENING DONE (2026-12-01, "finish hardening"): plan
        section 10/11 compliance — ONE log line per request
        (`[req] id= intent= dialog= msgs= draft=mode/len Nms
        outcome= end= dirs= speechLen=`) with NO subjects, bodies,
        slot values, or speech text (pre-hardening logs HAD speech
        snippets + dictated slots — redacted; a test asserts the
        redaction); verbose toggle = per-user `settings.json`
        (default ON, voice intents VerboseOnIntent/VerboseOffIntent,
        samples include "verbose on/off"); `[verbose]` adds Gmail
        status+latency lines (`src/gmail.js` via `src/log.js` flag)
        and chunk/list boundaries; log-share endpoint
        `GET /logs/<token>` (64-hex token: env `LOG_SHARE_TOKEN`,
        file `~/.config/alexa-mail-reader/log-share` mode 600, NEVER
        in chat — shell reads it into a variable for curl) returns
        24h/300 CloudWatch lines as plain text (IAM inline policy
        `cloudwatch-log-read` on `email-reader-lambda-role`;
        Function URL accepts HTTP-style {statusCode,headers,body}
        responses alongside plain skill responses — AWS docs
        confirmed); ShareLogsIntent emails the link to the user's
        own address (gmail.getProfile + sendMessage); 113 tests;
        ACCEPTANCE: public fetch returned 200 + 20 lines (first
        attempt raced the IAM attach and showed 0 lines — re-fetch
        OK); model with 3 new intents pushed to development
      - CERT RE-SUBMITTED 2026-12-01 21:28 UTC: id `GK2qUQtR`,
        SUCCEEDED 2026-12-02 09:08 UTC (est. Dec 4 — ~1.5 days
        early); **PUBLISHED 2026-12-05 19:45 UTC** (`publish-skill`
        MANUAL, list-skills live lastUpdated 2026-12-05T19:45:34Z
        = authoritative fresh-version signal; publications API
        lagged at IN_PROGRESS) — ships the 3 new voice phrases AND
        copies the freshly-saved dev linking config (nested secret)
        to live; user link retry after this publish is the test of
        the linking hypothesis
      - LINKING INCIDENT (2026-11-30/12-01): skill receives
        requests WITHOUT accessToken (link-prompt speech, logged);
        Alexa-app re-link fails ("cannot link the skill to Gmail at
        this time" / "Unable to link the skill at this time").
        Probes: Google token endpoint with local secret returns
        invalid_grant (client id+secret VALID); Google auth URL
        with all 3 scopes -> normal sign-in page (scopes valid);
        USER browser test = sign-in + consent ALLOWED -> Google
        fully healthy; the final pitangui error on that test is
        EXPECTED (hand-built URL has no Amazon state token).
        Fix attempt: dev accountLinkingClient re-PUT 204 with
        clientSecret NESTED INSIDE accountLinkingRequest (top-level
        secret = MISSING_REQUIRED_PROPERTY 400; live-stage PUT =
        403, live is only writable via publish). Working
        hypothesis: live-stage secret stale -> post-publish retry.
        If app link STILL fails after publish: walk the Alexa-app
        flow step by step (does any Google page appear?) and
        consider Amazon-webview/Google interplay. Diagnostic page
        left at `~/Desktop/gmail-link-test.html`.
      - LINKING RESOLVED (2026-12-05 20:34 UTC): **linking via the
        DEV TAB works and fixes everything** (Alexa app: More ->
        Skills & Games -> Your Skills -> Dev -> Email Reader ->
        Enable/Link; Google consent completes; tokens are
        ACCOUNT-level so live voice inherits the link — verified:
        CountIntent served 25 real messages, all Gmail calls 200,
        outcome=ok). KNOWN ISSUE: full link flows through the STORE
        entry (app or alexa.amazon.com) fail at Amazon's code
        exchange even though Google is healthy and dev/live config
        fields are identical (secret is write-only/unverifiable;
        live PUT = 403; publish copy did not cure it). WORKAROUND
        FOREVER: if the link ever drops again (Google revocation),
        re-link via the Dev tab — do not waste attempts on the
        store entry. Verbose logging confirmed LIVE (default on):
        [verbose] gmail status lines + [list]/[chunk] boundaries in
        CloudWatch; the [req] line is content-free (plan 10/11
        compliant). New phrases LIVE in store model: VerboseOn/
        VerboseOff/ShareLogs — ShareLogsIntent VERIFIED LIVE
        2026-12-05 (user spoke it, received the link email;
        token ROTATED afterward because the URL passed through
        chat — refresh means the emailed link from that test is
        dead; a fresh "share logs" issues the current key).
        Verbose voice flip (on/off) remains untested by user;
        default-on already proven from live CloudWatch lines.
        USER ACCEPTED 2026-12-05: opened the rotated log link from
        the second share-logs email and read the logs — Phase 6
        acceptance complete
- [ ] Phase 7 — optional extras (mark as read, contacts by name,
      cross-session drafts, APL)
- [x] Phase 8 — publishing (2026-11-14, user said "prepare to
      publish" — OVERRIDES plan section 4.3 "we are not publishing";
      trigger = Alexa+ hijack escalation, native-send incident above;
      CLOSED 2026-11-16: user's device test reached the cloud skill
      with zero hijacks, 3 entries 8:28-8:41 PM CST)
      - Privacy policy live: `docs/privacy-policy.html` served at
        `https://dcon4.github.io/alexa-mail-reader/privacy-policy.html`
        (GitHub Pages from `/docs`, enabled 2026-11-14, all URLs
        200-verified)
      - Full store listing in `skill-package/skill.json`:
        name/summary/description/examplePhrases (3, all contain
        "email reader")/keywords, icons `docs/icons/` 108+512 PNG
        (PIL-generated blue envelope, pixel-verified), category
        **COMMUNICATION** (server rejects PRODUCTIVITY, UTILITIES,
        BUSINESS, LIFESTYLE, ENTERTAINMENT, EDUCATION —
        INVALID_ENUM; COMMUNICATION accepted and fits email),
        isAvailableWorldwide, testingInstructions (simulator-based,
        reviewer-safe), privacyAndCompliance with usesPersonalInfo
        true — `usesHealthInfo` MUST NOT be sent (server returns
        DENIED_FEATURE_ACCESS for this vendor even when false)
      - Manifest PUT verified 202 + server read-back (direct SMAPI
        PUT with LWA token refreshed in-process from
        `~/.ask/cli_config`; ask-cli itself hides 400 violation
        bodies — `--full-response` does not help)
      - `submit-skill-validation` 76d4de65-e7a2-4a48-97bb-a3eea66b908a:
        REQUIRED "Initial functional tests" SUCCESSFUL; the only
        FAILED check is "instant live update eligibility"
        (RECOMMENDED importance — expected for a first publish)
      - NEXT: user approval → `ask smapi submit-skill-for-certification`
        → poll `get-certifications-list`/`get-certification-review`
        → `publish-skill` when certified
      - SUBMITTED FOR CERTIFICATION (2026-11-14 03:29 UTC, user said
        "submit"): `submit-skill-for-certification` with
        `--publication-method MANUAL_PUBLISHING` (certify first, run
        a final simulator check, then `publish-skill` — no user step
        in between) and version message "First public release..." ;
        certification id `jfKRUHVW` completed 2026-11-16 06:18 UTC
        with status SUCCEEDED (estimated 11-18 — two days early);
        certified-stage manifest read-back verified (Lambda endpoint,
        privacy URL, COMMUNICATION category)
      - **PUBLISHED 2026-11-16 14:26 UTC**: `publish-skill` (no date
        → immediate; status SCHEDULED → IN_PROGRESS → PUBLISHED),
        `list-skills-for-vendor` shows `stage: live`,
        `publicationStatus: PUBLISHED`; published stage was not
        enabled on the developer account by default —
        `set-skill-enablement -g live` (customerId from the auth
        token, no flag) enabled it; final live-stage simulate-skill
        SUCCESSFUL with real linked Gmail speech ("You have 25 or
        more unread messages..."). Dev stage remains for iteration;
        simulations on certified stage return 405 (sim works on
        development and live only). User's device test PASSED
        (8:28/8:39/8:41 PM CST entries all logged in CloudWatch with
        correct speech, zero hijacks) — old fallback retired
        2026-11-16: ngrok-alexa.service + alexa-local-server.service
        stop+disabled (re-enable only if Lambda ever fails)

Note: plan Phase 1 (standalone Gmail proof script) is folded into
Phase 3 — it would need an extra OAuth credential and a secret handoff
for no validation that Phase 3 does not already provide.

## Account identifiers

- Vendor ID: `M3BE8RO26ZG468`
- Skill ID: `amzn1.ask.skill.9c554724-207c-464e-a0e2-ae3158077bf5`
- Google Cloud project (shared with VoiceGmail): `359413552450`
- Google Web OAuth Client ID (public):
  `359413552450-0v005jcolutf5ctj40mnik8so436qdl6.apps.googleusercontent.com`
- Amazon redirect URIs for the Google OAuth client:
  - `https://pitangui.amazon.com/api/skill/link/M3BE8RO26ZG468`
  - `https://layla.amazon.com/api/skill/link/M3BE8RO26ZG468`
  - `https://alexa.amazon.co.jp/api/skill/link/M3BE8RO26ZG468`

## Key files

| Path | Purpose |
|------|---------|
| `skill-package/skill.json` | manifest |
| `skill-package/interactionModels/custom/en-US.json` | intents, invocation name |
| `src/index.js` | Lambda handler (stub until Phase 2) |
| `.github/workflows/ci.yml` | tests + bundle artifact |

## Rules

- Author identity for AI-generated commits is `dcon4 <dcon4@gmail.com>`.
- Never print the Google client secret, AWS keys, LWA tokens, or the
  ASK CLI refresh token in chat, logs, or files the user reads. The
  user pastes secrets directly into console fields.
- Verbose logging toggle and a token-protected log-share endpoint are
  required in Phase 6 (plan section 10); treat them as non-negotiable
  like the VoiceGmail share button.
- After every push to `main`, poll the workflow run to green and
  report the artifact, per the global CI monitoring rule.
- One user-facing step at a time; the user is sighted but non-technical
  and drives everything by TTS.
