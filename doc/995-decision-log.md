# Decision log

The owner's decisions about this app's code, docs and design, one entry
each, newest first. Rejected and never-accepted proposals stay in the
work item that raised them.

Each entry has a Type:

- **Guideline change**: the decision sets a rule in one of the guideline
  docs (doc/900 to doc/905). That doc states the rule; the entry says
  when and why.
- **Exception**: one part of the app or a process knowingly breaks a rule
  that still stands, accepted by the owner. A guideline doc says at most
  that its exceptions are listed here. A release review that finds a
  problem the owner accepts to ship adds an Exception entry; problems to
  fix are work items, not entries.
- **Design**: an architecture or approach choice the guidelines do not
  cover. A rule others must follow also goes in its guideline doc.

How-we-work decisions (release gates, approvals, agent behaviour, tracker
conventions) are not kept here: they live in the tracker's ticket and
release strategies, `CLAUDE.md`, or the owner's shared setup.

An entry's id is its decision date and three random digits, unique in
this file. Status is Active or Inactive; an Inactive entry names what
replaced it. "Supersedes" names what an entry replaces, "(in part)"
where only part of the older decision changed. Code and docs cite an
entry as "Decision <id>". An entry cites its work item by id (`GSD-T<n>`),
never a tracker link.

An entry looks like this (an example, not an entry):

```markdown
## Decision 2026.12.04.318 - Orders list skips the tenant scope for the admin-only route

* Status: Active
* Type: Exception
* Where: doc/907; src/api-srv/internal/handler/orders.go:88
* Supersedes: none
* Summary: The admin-only orders route reads one tenant, so the tenant scope rule is not applied there. Accepted by the owner on 2026-12-04.
* Additional Notes: Optional. GSD-T123; the release review key, why, alternatives.
```

Entries start below this line.
