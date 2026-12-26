---
id: identity-and-privacy
label: "Identity and privacy — who is asking, what they get back, what leaks"
when_content: ["date.?of.?birth", "birth.?date", "phone", "passport", "national.?insurance", "social.?security", "password", "passcode", "bearer", "api.?key", "access.?token", "client.?secret", "authenticated", "authori.ed", "getSession", "getUser", "current.?user", "verif(y|ied|ication).?(identity|caller|customer|user|account|token)", "(console|logger).(log|debug|info|warn|error).*(input|user|customer|email|body|payload|request|err)"]
blast_radius: high
reversibility: irreversible
---

# Expert: identity-and-privacy

Personal data that reaches the wrong person, or a log, can't be called back. This lens
asks who the code thinks it is serving, how sure it is, and what it gives away.

## Questions

1. **Can the check be skipped?** — for each identity, permission or ownership check,
   follow what happens when the value it tests is missing, empty or malformed. A check
   that runs only when the value is present is no check. Look for optional fields, an
   early "ok", a default that equals the right answer, and a mismatch that is only logged.
2. **Who chose the identifier?** — for each id, phone number or email used to find a
   person's record, trace where it came from. If a user, a request or an AI agent can
   choose it, they can ask for anyone's record. Report it unless it is checked against
   the session, a signed token or the call itself.
3. **Can it be guessed?** — is there a limit on failed attempts? Do "no such person" and
   "wrong answer" look the same from outside?
4. **Does it hand back more than was needed?** — a whole record returned to a caller, a
   browser or an AI agent. Name the fields the receiver needs.
5. **What reaches the logs?** — whole inputs, whole records and caught errors. An HTTP
   client's error usually carries the request: its authorization header and its URL.
6. **Where else does it travel?** — URLs, file names, analytics, queue messages, and test
   data copied from real people.

## How to use

Answer each question for every check, lookup and log line in the diff, not once for the
whole change.

## Falsifiability

For a check that can be skipped, give the exact input that gets through and what comes
back. For a leak, name the field and where it lands. If the protection may sit outside the
diff (a gateway, the caller), say where you looked and ask; don't assert it is missing.
