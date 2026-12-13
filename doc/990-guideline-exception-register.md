# Guideline exception register

Problems a release review found against a rule in the `doc/` guidelines
(`doc/900`, `doc/904`, `doc/905`) and staff accepted to ship as they are.
This is the only place such an exception lives: not a code comment, not
a doc aside. One row each; rows stay after the release, so the next
review skips them. `release` is the review's timestamp; `status` is
`open` until staff answer, then `accepted`. A derived app starts with
no rows.

| id | key | guideline | where | why accepted | release | status |
|---|---|---|---|---|---|---|
