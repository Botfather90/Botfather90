## Brandon Da Costa

Founder of [Digiton Dynamics](https://www.digiton.ai), an AI operations and automation studio. I take AI agents from demo to production: the scheduling, the guardrails, and the governance that decide whether an autonomous system is safe to leave running unattended.

Most of my work is private (client systems, product code). What I open source is the infrastructure underneath it, the pieces that are useful to anyone building in the same space, extracted and genericized so they stand on their own.

### Open source

**[agent-fleet](https://github.com/Botfather90/digiton-agent-fleet)**
Run scheduled autonomous agents (launchd, cron, systemd) with built-in send-rails so they never go rogue: a global kill switch, do-not-contact list, recipient allowlist, dedupe, and a daily cap, all checked by one pure function before any irreversible action can fire. Zero-dependency Node, safe by default. Built after an unguarded sender of mine went rogue in production.

**[overshadow](https://github.com/Botfather90/overshadow)** (npm: overshadow-js)
Building-to-building overshadowing and sun geometry for JS and TS. Give it a proposed building and its neighbours, get who falls in the shadow, with a green/amber/red separation verdict. Plus zero-dependency GeoJSON geometry (accurate area, a centroid that actually sits inside the parcel) and an OSM footprint snapper. Extracted and genericized from Parci.

### What I build

[Parci](https://www.parci.eu): an AI real-estate feasibility platform for Portugal and Estonia, automated buildability and solar-exposure analysis on any parcel.

[Digiton Dynamics](https://www.digiton.ai): AI operations and automation for teams that need agents shipped, governed, and kept running, not just prototyped.

The through-line is the same every time: embed in the real problem, build the production system, then pull the reusable core out into something anyone can use.

Portugal and the EU. Reach me at contact@digiton.ai
