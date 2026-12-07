[project]
name = "SoDA Platform"
tagline = "SoDA's internal API and Discord bots. (contributor)"
link = "https://github.com/asusoda/platform"
status = "active"
year = "2023"
stack = ["Python", "Flask", "JavaScript", "Podman"]

[content]
A modular internal API and set of Discord bots for the Software Developers Association. A Flask server handles API requests, Discord bot interactions and data management across every module.

It runs event registrations, member points, a merch storefront, calendar sync and multi-organization administration for 2,000+ students.

Built with the [Software Developers Association](https://thesoda.io) at ASU. My part: 130 commits between Sep 2023 and Oct 2025, as a core contributor and co-architect.

- Built the original auth layer: Discord OAuth2 sign-in, JWT tokens with refresh logic and auth decorators, later session tokens and multi-organization support with an org switcher and SuperAdmin view
- Split the early codebase into client and server modules, a structure ~10 contributors have since built on
- Set up the first deployment path: a Dockerfile, a deploy script and a GitHub Actions workflow that deployed over SSH on every push
- Onboarding and operational improvements contributed to a 20% increase in member retention
