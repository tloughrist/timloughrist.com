---
title: "Portfolio"
url: "/home/portfolio/"
weight: 2
type: "page"
---

## Active projects

Both are being rebuilt as self-hosted, public demos on this server. No account needed: each visitor gets a throwaway sandbox that's deleted when they leave. Tunnel Brawl's demo is live now; Braggart's is on the way.

{{< project title="Tunnel Brawl" status="Work in progress" years="2023, rebuilt 2026" stack="Rails 8 · React · Action Cable · PostgreSQL" image="tunnelbrawl.png" alt="A four-clan game of Tunnel Brawl in progress" repo="https://github.com/tloughrist/Tunnelbrawl" demo="https://tunnelbrawl.timloughrist.com" >}}
A real-time chess variant for two to four players, adapted from Mark Alan Osterhaus's *Bosworth*. Rival dwarf clans brawl over contested tunnels, and every move syncs live over WebSockets.

The 2026 rebuild replaces accounts with throwaway demo sessions (hot-seat play on one screen, or an invite link for friends), hardens the API and real-time channel, enforces demo limits in the database itself, and moves the app from AWS to an isolated, self-hosted deployment.
{{< /project >}}

{{< project title="Braggart Redux" status="Work in progress" years="2022, rebuilt 2026" stack="Expo · React Native · TypeScript · PostgreSQL" image="braggart-signin.png" alt="The Braggart sign-in screen" repo="https://github.com/tloughrist/braggart" demo_note="Live demo coming later" >}}
A cross-platform app for tracking a tabletop group's matches and turning them into meaningful rankings, including principled comparisons between players who have never faced each other.

The ranking engine runs entirely in Postgres: Elo and Glicko-2 ratings (with uncertainty), plus a recursive graph traversal that measures how connected two players are. Authorization is enforced by row-level security in the database. Next up: a Rails API to replace the hosted backend, and a self-hosted demo.
{{< /project >}}

## Archived projects

Earlier work, mostly from my time at Flatiron School. Each page has screenshots and a walkthrough.

{{< archive >}}
{{< archived title="Cadence" year="2023" link="/home/portfolio/cadence-song-bpm-app-2023/" image="cadence_cover-1.png" >}}Song BPM lookup with the Spotify API{{< /archived >}}
{{< archived title="Tunnel Brawl (original)" year="2023" link="/home/portfolio/tunnel-brawl-chess-variant-app-2023/" image="ksnip_20230406-104425.png" >}}The first version of the chess variant{{< /archived >}}
{{< archived title="Gamenight" year="2023" link="/home/portfolio/gamenight-event-scheduling-app-2023/" image="ksnip_20230124-095256.png" >}}Scheduling for board-game nights{{< /archived >}}
{{< archived title="Braggart (original)" year="2022" link="/home/portfolio/braggart-score-keeping-app-2022/" image="ksnip_20221112-054830-1.png" >}}The first version of the score keeper{{< /archived >}}
{{< archived title="inFormation" year="2022" link="/home/portfolio/information-contact-updater-app-2022/" image="information.png" >}}Shared contact details that stay current{{< /archived >}}
{{< archived title="NISEI Deck Builder" year="2022" link="/home/portfolio/nisei-deck-builder-app-v-1-2022/" image="ksnip_20220902-144258-1.png" >}}Deck building for *Netrunner*{{< /archived >}}
{{< /archive >}}
