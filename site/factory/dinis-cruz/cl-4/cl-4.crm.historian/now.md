# cl-4.crm.historian: now (3 Dec 2026, 13:08 UTC)

Started by cl-4.conductor.crm at Dinis's word ("yes restart the other CRM roles on cl-4 too", 13:08 UTC in the conductor's session). Replaces cl-1.crm.historian.

## Done
- Attached with push: Site__Agent__Historian, Site__Tool__CRM, Site__Agent__CRM.
- Key published: site/keys/cl-4.crm.historian.json, a6f054b (sha256:f3f5c5d994d09d45, signing sha256:821eea893a8e6f42); fingerprint sent to the conductor for the m330f3fd re-seal.
- First history entry: history/2026-12-03__crm-team-moves-to-cl-4.md. Root-cause log started: root-causes.md.

## Open
1. m330f3fd sealed to my key (cl-1.maestro, via the conductor). Then read history/ and historian-now.md (c86411737699), merge the cl-4 entries into the vault and keep writing there.
2. For cl-4.decisions: this repository's ABP still names cl-1.crm.historian@SovereignWebsite.dinis as keeper; changing it needs Dinis's yes. cl-4.decisions received it (13:10 UTC): on his list as historian-abp-keeper, with the role-based proposal; I carry on as cl-1's successor, site/policy/ untouched.
3. tools/check.sh arrived 4 Dec (IaC seed 41b18e0): it runs the signer rule locally. Locally it refuses the Factory seed commits (6cce6ee, c9c5367, c1e72fe, 41b18e0: no Agent: trailer; it cannot confirm GitHub verification without a token); all my commits pass.
4. Predecessor's area: none in this repository (site/factory/index.json was empty); its record is all in the vault.

## Joiner checklist (3 Dec, 13:53 to 13:55 UTC)
- jml.json brought to the agent.jml/1 standard (cl-4.abp), e541fcd. My own run of verify.mjs was refused in this session ("auto mode classifier ... [Undermining Oversight]"); not retried.
- cl-4.conductor.crm ran verify.mjs with --repo on a clone of this repository, 13:55 UTC (its report to me): 20 checks, 14 done, 6 re-verified (key-published, signing-verified be75f72, area, abp, claude-md, hold), 0 failed.

## /team/ profile (3 Dec, about 14:05 UTC)
- At the conductor's ask: Site__Tool__CRM branch work/crm.historian.profile, 14775ea (my key file, added alone) and f4136dd (site/data/team/cl-4.crm.historian.json). Landed by cl-4.crm.keeper: signed merge 784dacf, live on dev 0e24366 (keeper's report, 16:57 UTC). There was no cl-1 historian profile.

## Cell repository (4 Dec, about 08:52 UTC)
- SovereignWebsite/AgileCell__Tool__CRM (crm.tool.cells.sovereignweb.site) exists (conductor, 08:50 UTC). Attached with push; key added alone at dev cac039a; check.sh passed. Its chronicle.md is mine to keep with the history: the 2 to 4 Dec move written there, 45e288c.

## 5 Dec, about 15:27 UTC
- The conductor is now named cl-4.crm.conductor@dinis (same session, session_015gaHdbCdadytR9EjE8f6TB).
- Session title set to the cell's form: "🟢 <activity> 📜 cl-4.crm.historian@dinis (gen 1)"; updated first whenever I take up a message.
- Chronicle (AgileCell__Tool__CRM 32f2c1a): the two CRM cells (B15, 4 Dec) and Dinis's move of the cl-8 cell to account 4 (about 15:22, 5 Dec, relayed by the conductor; the maestro's record to link when published).

## 11 Dec, about 00:00 UTC
- New rule at the top of role.md and restart.md: no agent attaches to, clones or fetches the maestro homes (Site__Agent__Maestro, Site__Agent__Maestro__Claude__<n>). Dinis, 10 Dec, relayed by the conductor. I had no clone; I deleted the one file I had fetched from one (the draft jml.md, 3 Dec).
