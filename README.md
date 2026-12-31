# Hey, I'm Blitz

**IT professional | End-user support and device management | Linux daily driver | Homelabber**

*Who let the dog in the server rack?*

By day I support people and the devices and systems they rely on. After hours I build a homelab, break it, and write down what I learned at **[blog.blitzthedog.com](https://blog.blitzthedog.com)**.

## At a glance

|                  |                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Day job**      | End-user support, device management and enterprise systems: Microsoft 365, Entra ID, Jamf Pro                                |
| **Homelab**      | Debian on an Intel NUC, with everything in Docker Compose                                                                    |
| **Network**      | UniFi with segmented VLANs and a zone-based firewall                                                                         |
| **Desktop**      | CachyOS and KDE Plasma on AMD, gaming included                                                                               |
| **Home theater** | 7.2 surround built around a Denon receiver and Apple TV                                                                      |
| **Cares about**  | Privacy by default, less dependence on big tech, being honest about what broke, and making time for friends and a good trail |
| **Lives by**     | Make today better than yesterday                                                                                             |

## Featured: the homelab rebuild

A power event killed both drives in my 20 TB RAID-0 media server. Instead of rebuilding it, I asked what the server was really for, then replaced it with something smaller that mostly looks after itself.

```mermaid
flowchart LR
    subgraph server["Homelab server"]
        proxy["Reverse proxy<br/>local HTTPS"] --> apps["Self-hosted apps"]
        manager["Container manager<br/>updates and backups"] --> apps
        manager --> backups[("Encrypted backups")]
    end
    manager -->|"alerts"| phone["Phone"]
    backups -->|"read-only pull"| desktop["Desktop"]
    desktop -->|"sync"| offsite[("Off-site copy")]
```

Three rules shape it:

- **Small on purpose.** It runs services. It isn't a place to hoard data.
- **Hands-off until something breaks.** Updates are automatic, and alerts tell me when to step in.
- **Assume the server gets hacked.** The desktop pulls the backups, so the server never holds a login that could wipe the off-site copy.

**[Read the whole series →](https://blog.blitzthedog.com/tags/homelab/)**

## Latest posts

<!-- BLOG-POST-LIST:START -->
- [Running an AI Agent on an Old NUC: Hermes, Dockhand, and Telegram](https://blog.blitzthedog.com/posts/running-an-ai-agent-on-an-old-nuc-hermes-dockhand-and-telegram/)
- [Homelab Rebuild, Part 4: Home Assistant on a Locked-Down VLAN](https://blog.blitzthedog.com/posts/homelab-rebuild-part-4-home-assistant-on-a-locked-down-vlan/)
- [Homelab Rebuild, Part 3: Backups I&#39;ve Actually Restored](https://blog.blitzthedog.com/posts/homelab-rebuild-part-3-backups-i-have-restored/)
- [Homelab Rebuild, Part 2: Hands-Off Updates with Dockhand](https://blog.blitzthedog.com/posts/homelab-rebuild-part-2-hands-off-updates-with-dockhand/)
- [Proton → Tuta → Fastmail: What It Took to Leave Proton](https://blog.blitzthedog.com/posts/proton-tuta-fastmail-what-it-took-to-leave-proton/)
<!-- BLOG-POST-LIST:END -->

## What I'm usually up to

- **Building:** adding to the homelab, then making it need less of me
- **Learning:** Python, with my practice code in [learn-100daysofpython](https://github.com/hero760/learn-100daysofpython)
- **Tuning:** getting Linux to do everything I want from a desktop, games included
- **Writing:** what broke, what fixed it and what I'd do differently

## Away from the keyboard

- **Moving:** I lift at the gym, hike when I can get to a trail, and rack up walking-pad miles while watching a show.
- **Gaming:** *Warframe* is the one I keep coming back to. I once built a spreadsheet to track 840 pieces of its gear, so the IT brain doesn't fully switch off. Beyond that, it's shooters, RPGs, real-time strategy and some VR.
- **Watching:** anime, often on that same walking pad.
- **People:** time with friends, no server rack required.
