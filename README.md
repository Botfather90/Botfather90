## Brandon Da Costa

Founder of [Digiton Dynamics](https://www.digiton.ai), an AI operations and
automation studio. I work on the part of AI systems that decides whether they
can safely run outside a demo: scheduling, guardrails, auditability, and
operational handoff.

Most of my work is private: client systems, product code, and internal
operations. The public repos are the reusable pieces underneath that work,
extracted so they can stand on their own.

### Open source

**[agent-fleet](https://github.com/Botfather90/digiton-agent-fleet)**
Run scheduled autonomous agents (launchd, cron, systemd) behind one safety
gate: global kill switch, do-not-contact list, recipient allowlist, dedupe, and
daily cap, all checked by a pure function before any irreversible action can
fire. Zero-dependency Node, safe by default on a fresh clone.

**[overshadow](https://github.com/Botfather90/overshadow)** (npm: overshadow-js)
Building-to-building overshadowing and sun geometry for JS and TS. Give it a
proposed building and its neighbours; get who falls in the shadow, with a
green/amber/red separation signal. Includes zero-dependency GeoJSON geometry and
an OSM footprint snapper. Extracted and genericized from Parci.

### What I build

[Parci](https://www.parci.eu): an AI real-estate feasibility platform for
Portugal and Estonia, with buildability and solar-exposure analysis on supported
parcels.

[Digiton Dynamics](https://www.digiton.ai): AI operations and automation for
teams that need agents shipped, governed, and kept running, not just prototyped.

The pattern is the same each time: work inside the real operational problem,
build the production system, then extract the reusable core.

Portugal and the EU. Reach me at contact@digiton.ai
