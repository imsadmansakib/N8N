# Agency manager

A single-page app for projects, tasks, payments, monthly costs, staff salary,
promotion budget, lead targets and follow-ups.

`index.html` is the whole app. It runs as a claude.ai artifact and uses that
runtime's `db`, `user` and `downloads` capabilities, so opening the file directly
shows a "saved data is not available" message.

Database access rules (declared on the artifact):

| Path | Read | Write |
| --- | --- | --- |
| everything (projects, payments, expenses, recurring) | Editor, Owner | Editor, Owner |
| `tasks`, `leads` | Contributor and up | Contributor and up |
| `months` (lead target, promotion budget) | Contributor and up | Editor, Owner |
