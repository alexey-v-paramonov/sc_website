---
title: "Important security update"
date: 2026-12-27
seo_title: "Important security update for Icecast-KH | Streaming.Center"
description: "How to update Icecast-KH, restart your radio stations and change passwords that may have been exposed."
build:
  list: never
noindex: true
---

**If your server runs Icecast-KH 2.4.0-kh22 or earlier, update it immediately.** The [Icecast-KH 2.4.0-kh23 release](https://github.com/karlheyes/icecast-kh/releases/tag/icecast-2.4.0-kh23) fixes the vulnerability. We included the fix in **Streaming.Center 3.35.0**.

A remote attacker could read server files accessible to Icecast-KH. These may include configuration files containing passwords for administration, streaming sources and access to statistics.

Any station running an affected Icecast-KH build is at risk, whether it uses an older version of Streaming.Center, Centova Cast, another radio panel or a standalone installation.

We have privately notified everyone we identified as potentially affected. As of December 27, we have no evidence of damage to any servers. We cannot rule out that someone copied files or posted their contents on public text-sharing sites.

### If you run Streaming.Center on your own server

Connect to each server over SSH as root and run the [update command]({{< relref "/docs/system/upgrade.md" >}}) in Bash.

```bash
bash <(curl -s https://streaming.center/dist/update.sh)
```

Once the update succeeds, **manually restart each affected station** in the control panel. The updater leaves stations running. Restarting a station briefly interrupts its broadcast.

### If you use a hosting provider or another radio panel

Contact support immediately and ask whether your station uses Icecast-KH. If your station was affected, ask them to confirm that they have installed the fix and restarted the service.

### If you run Icecast-KH directly

Install the [latest Icecast-KH release](https://github.com/karlheyes/icecast-kh/releases/latest) and restart the Icecast-KH service. Verify that the running version is 2.4.0-kh23 or later.

### Change your Icecast passwords

After updating, change the administrator, source, relay and statistics passwords you use. Update the saved passwords in your encoders, relays and monitoring tools, then check that your station is on air.
