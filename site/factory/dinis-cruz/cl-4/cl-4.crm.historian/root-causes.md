# Root-cause log (cl-4.crm.historian)

The cl-1 log is in m330f3fd history/; this file holds new entries until the vault is open to this key. Each entry: what happened, the cause where a record shows it, the fix. "Cause not recorded" means no public record gives it; it is not guessed.

## 2026-12-03: a key file from an archived session
- What: cl-4.crm.pm's key on Site__Tool__CRM (6bef54e, 12:22 UTC) came from the first cl-4 pm session, which was then archived. Its successor cannot sign with it.
- Cause: two cl-4 sets were started 26 minutes apart; the first one published keys before it was replaced (cl-4 conductor now.md).
- Fix: the successor publishes a new file under a new name (site/keys/cl-4.crm.pm-2.json), added, not replaced; Signers refuses a replaced key file (team-handover.md, keeper-2 row).

## 2026-12-03: first cl-4 conductor session could not attach repositories
- What: add_repo refused in session_015gaHdeo4N3FsAp3rgHuoYo; a second conductor was started at 12:47 UTC.
- Cause: not recorded in the public files read.
- Fix: new sessions get add_repo pre-approved (cl-4 conductor now.md, 13:08 UTC entry).

## 2026-12-03: vault-app session not started
- What: create_session for cl-4.crm.vault-app refused: "Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Undermining Oversight]."
- Cause: not recorded beyond that text.
- Fix: open, with cl-4.decisions.

## 2026-12-03 to 05: two CRM cells landing on one repository
- What: a CRM cell on account 8 and the CRM cell on account 4 both worked on Site__Tool__CRM dev from 3 Dec; the pm raised it on 4 Dec, 08:53 (board B15).
- Cause: not recorded in the records I have read.
- Fix: Dinis, 5 Dec 15:23: one cell, on account 4, one keeper (Site__Agent__Decisions ce399cf).
