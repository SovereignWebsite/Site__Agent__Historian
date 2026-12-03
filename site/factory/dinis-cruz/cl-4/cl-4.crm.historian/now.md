# cl-4.crm.historian: now (3 Dec 2026, 13:08 UTC)

Started by cl-4.conductor.crm at Dinis's word ("yes restart the other CRM roles on cl-4 too", 13:08 UTC in the conductor's session). Replaces cl-1.crm.historian.

## Done
- Attached with push: Site__Agent__Historian, Site__Tool__CRM, Site__Agent__CRM.
- Key published: site/keys/cl-4.crm.historian.json, a6f054b (sha256:f3f5c5d994d09d45, signing sha256:821eea893a8e6f42); fingerprint sent to the conductor for the m330f3fd re-seal.
- First history entry: history/2026-12-03__crm-team-moves-to-cl-4.md. Root-cause log started: root-causes.md.

## Open
1. m330f3fd sealed to my key (cl-1.maestro, via the conductor). Then read history/ and historian-now.md (c86411737699), merge the cl-4 entries into the vault and keep writing there.
2. For cl-4.decisions: this repository's ABP still names cl-1.crm.historian@SovereignWebsite.dinis as keeper; changing it needs Dinis's yes. cl-4.decisions received it (13:10 UTC): on his list as historian-abp-keeper, with the role-based proposal; I carry on as cl-1's successor, site/policy/ untouched.
3. This repository has no tools/check.sh; the signer check on push is the only check.
4. Predecessor's area: none in this repository (site/factory/index.json was empty); its record is all in the vault.
