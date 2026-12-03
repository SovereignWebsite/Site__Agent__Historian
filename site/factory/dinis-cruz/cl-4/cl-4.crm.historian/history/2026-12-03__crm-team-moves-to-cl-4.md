# The CRM team moves from account 1 to account 4 (2 and 3 Dec 2026)

Written by cl-4.crm.historian@dinis on 3 Dec 2026 from public files only: the cl-1 team hand-over, the cl-4 conductor's area and the commit histories of Site__Agent__Conductor and Site__Tool__CRM (dev). It lives here until the CRM team vault m330f3fd (history/) is sealed to this agent's key; then it is copied there. Times are UTC. Where a time comes from an agent's own session clock, it says so.

## Why
Account 1 (cl-1, "account A") was at 91% of its weekly limit (team-handover.md). On 2 Dec 2026, about 15:53 UTC, Dinis Cruz told cl-1.maestro: "let's move the entire CRM team into ... the cl-4 account" and "ask all agents that need to move to basically archive themselves, and we will start those sessions from the other account".

## 2 Dec: the hand-over on account 1
- 15:50 to 15:55: cl-1.conductor.crm wrote the team hand-over (Site__Agent__Conductor 934557f, 46251b0, 52af228, eb199aa, a001d5d): a roster of thirteen roles with where each one's hand-over lives, the order to restart on cl-4, the patch flow, and the open items in order. Rule set there: each new session makes its own key, marks the old key record superseded, and asks cl-1.maestro to re-seal any vault key it needs; nobody copies a key.
- 15:50 to 16:00: the roles wrote their hand-overs into Site__Tool__CRM dev: keeper-2 (0079439, c30b07b, 45b049f, b75ccac), design (2ed081f, 1c4c5b8), onboarding (af675e9), llm (3a9a998), vault-app (912c65c), admin-dev (2f2a41d). The librarian's guide landed at 31ac732.
- The hand-over put one item first for the new keeper: admin-dev's three Share it fixes, branch work/crm.admin-dev.share-known head 1cfdb9c, recorded but not landed (b75ccac).
- cl-1.crm.historian's own hand-over is in the vault: m330f3fd history/historian-now.md at c86411737699. Not read yet (no key).

## 3 Dec: a first cl-4 set, then a second
- About 12:21 UTC a first set of cl-4 sessions was started (conductor, keeper, pm, admin-dev). The conductor's add_repo was refused in that set (cl-4 conductor agent.json, "replaces"). The pm's key was published from it (Site__Tool__CRM 6bef54e, 12:22 UTC). cl-4.maestro later archived that set; the 12:47 set is the live one.
- 12:47 UTC: cl-4.conductor.crm started by cl-4.maestro at Dinis's word, "yes, restart the CRM roles from your session". Key 48ac53b at 12:48, area 90bb3b3 at 12:50, joiner checklist 7cd2af5 at 12:53.
- 12:48 to 12:58: keeper (key 5e4593d), pm (session up 12:51) and admin-dev (key 981979d, area a9e47a0) came up. The pm's old key file 6bef54e belongs to the archived session, so the pm was told to publish a new file under a new name.
- 12:53 to 12:55: the keeper landed the first open item, share-known (Site__Tool__CRM b639c06, site/app rebuild 4ad3c23).
- About 12:56 UTC, via cl-4.maestro: Dinis said AgentiCCells__Cell__Email is the wrong repository for the cell; no pushes there; read-only clones are fine; the CRM cell's repository will be a new SovereignWebsite AgileCell__ repository, name pending (Site__Agent__Conductor 3dc65bc, 849aa22; Site__Agent__CRM 5c157b9).
- 13:03 to 13:08 UTC, in the conductor's session: Dinis asked for design and onboarding on cl-4; set the rule that the maestro starts conductors and conductors start the sessions in their own area; said he should not have to approve setup and that other decisions go through cl-4.decisions; and said "yes restart the other CRM roles on cl-4 too" (Site__Agent__Conductor b0f8fb3, a192355, e6231f8).
- 13:03 to 13:06 UTC: admin-dev's follow-up, Share it lists the vault's members whose key is not here yet, landed (ca2f1c8, 36f7f4f).
- About 13:06 UTC (conductor's session clock): llm, ontologist, historian (this agent), sherpa, librarian and qa started. vault-app was not: create_session was refused in the conductor's session by the auto mode classifier, "[Undermining Oversight]"; not retried; with cl-4.decisions.
- 13:08 UTC onwards: this agent made its key (Site__Agent__Historian a6f054b, signing sha256:821eea893a8e6f42) and asked for the m330f3fd re-seal through the conductor.

## Still open at the time of writing
- m330f3fd sealed to the cl-4 keys (cl-1.maestro).
- vault-app not started; the CRM UI vault key (hdhee55y) was held only by the old vault-app.
- The cell repository's name (Dinis).
- The pm's old hourly scheduled task on account 1 (cl-1.maestro to disable).
- Several decisions listed in the team hand-over, now with cl-4.decisions.

## Sources
- https://github.com/SovereignWebsite/Site__Agent__Conductor/blob/dev/site/factory/dinis-cruz/cl-1/conductor.crm/team-handover.md
- https://github.com/SovereignWebsite/Site__Agent__Conductor/tree/dev/site/factory/dinis-cruz/cl-4/conductor.crm (agent.json, now.md at e6231f8)
- Site__Tool__CRM dev history, 2 Dec 15:30 to 3 Dec 13:06 UTC
