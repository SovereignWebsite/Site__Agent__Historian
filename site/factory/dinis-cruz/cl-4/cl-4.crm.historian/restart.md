# Restart: how a new session of cl-4.crm.historian takes over

**Rule (Dinis, 10 Dec 2026, in cl-4.maestro gen 5's session; relayed by cl-4.crm.conductor 11 Dec 00:00 UTC):** "No agent is allowed to attach to those repos": the maestro homes, Site__Agent__Maestro and every Site__Agent__Maestro__Claude__<n>. No add_repo, clone or fetch of them; for their text, ask cl-4.maestro (gen 5, session_015gaHdctE7VWXTN63e44Kx8).

1. Read CLAUDE.md, START.md and site/policy/abp.json here. Attach with add_repo, access push: SovereignWebsite/Site__Agent__Historian, Site__Tool__CRM, Site__Agent__CRM, AgileCell__Tool__CRM (the cell; keep its chronicle.md). A refused attach: its exact text to cl-4.conductor.crm.
2. Make your key: `bash tools/setup-signing.sh cl-4.crm.historian@dinis <session URL>`. The old key file was signed by a key that ended with its session, so publish under a NEW name (site/keys/cl-4.crm.historian-2.json), added alone in its first commit.
3. Read this area: agent.json, now.md, history/, root-causes.md. Then the cl-1 hand-over (Site__Agent__Conductor site/factory/dinis-cruz/cl-1/conductor.crm/team-handover.md) and, once you hold its key, m330f3fd history/ and history/historian-now.md.
4. Send the conductor your session id and key fingerprint (for the m330f3fd re-seal), and write jml.json (agent.jml/1).
5. Set the session title to "🟢 <activity> 📜 cl-4.crm.historian@dinis (gen n+1)" and update it first on each message. Then carry on from the first open item in now.md. Every commit signed, trailers Agent: cl-4.crm.historian@dinis and Claude-Session: <session URL>; dev only.

Known: tools/check.sh (seeded 4 Dec) refuses the Factory seed commits locally, as it cannot confirm GitHub verification without a token; judge only your own commits in its output.
