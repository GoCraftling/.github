# Craftling

**Minecraft servers that spin up in seconds — each one its own isolated microVM.**

[craftling.io](https://craftling.io)

---

Craftling is an open-source platform for hosting Minecraft servers on a fleet
of machines. Every game server runs inside its own
[Firecracker](https://firecracker-microvm.github.io/) microVM, so worlds are
isolated from one another with the security boundary of a VM and the startup
speed of a container.

The platform is built around a single idea: a **control plane** decides *what*
should be running, and a **reconciler** continuously drives reality toward that
desired state — placing each server on a host with capacity, booting its
microVM through a host **agent**, and tearing it down on delete. The control
plane never touches the hypervisor; only the agents do.

## How it fits together

| Piece | Role |
| ----- | ---- |
| **Control plane** | HTTP API (auth, roles, owner-scoped server CRUD), scheduler, and the desired-state reconciler. |
| **Scheduler** | Places each server on a `ready` host with enough CPU/memory and atomically reserves that capacity. |
| **Host agent** | Runs on every fleet host; provisions, starts, stops, and tears down local microVMs on request, and heartbeats its capacity back. |
| **Firecracker runtime** | Boots each server as a real microVM from a per-version Minecraft rootfs image. |

## Repositories

- **[Craftling](https://github.com/GoCraftling/Craftling)** — the platform itself: Go control plane + host agent, the scheduler, the reconciler, and the Firecracker runtime. Start here; its [README](https://github.com/GoCraftling/Craftling#readme) and [`docs/PLAN.md`](https://github.com/GoCraftling/Craftling/blob/main/docs/PLAN.md) cover the architecture and phased roadmap.
- **[craftling-templates](https://github.com/GoCraftling/craftling-templates)** — server templates.

## Team

A small core team stewards Craftling across the control plane, the host agent,
and storage — alongside everyone who sends a pull request.

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://github.com/aarani"><img src="https://github.com/aarani.png" width="80" height="80" alt="Afshin Arani"/><br/><sub><b>Afshin Arani</b></sub></a><br/>
      <sub>@aarani · infrastructure</sub><br/>
      <sub>Project lead. Resident Minecraft player, owns the infra, pays the bills.</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/namiashkan16"><img src="https://github.com/namiashkan16.png" width="80" height="80" alt="Ashkan A. Nami"/><br/><sub><b>Ashkan A. Nami</b></sub></a><br/>
      <sub>@namiashkan16 · ghost</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/SabaEmamjomeh"><img src="https://github.com/SabaEmamjomeh.png" width="80" height="80" alt="Saba Emamjomeh"/><br/><sub><b>Saba Emamjomeh</b></sub></a><br/>
      <sub>@SabaEmamjomeh · scheduler</sub><br/>
      <sub>Mastermind behind the agents, never been invited to play Minecraft.</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/monajemi-arman"><img src="https://github.com/monajemi-arman.png" width="80" height="80" alt="Arman Monajemi"/><br/><sub><b>Arman Monajemi</b></sub></a><br/>
      <sub>@monajemi-arman · storage / net</sub><br/>
      <sub>2nd resident Minecraft player, likes to rewrite everything in RUST.</sub>
    </td>
  </tr>
</table>

## Built with

Go · [Gin](https://github.com/gin-gonic/gin) · PostgreSQL · [Firecracker](https://firecracker-microvm.github.io/) · Docker

## License

Craftling is released under the **GNU Affero General Public License v3.0**
([AGPL-3.0](https://github.com/GoCraftling/Craftling/blob/main/LICENSE)).
