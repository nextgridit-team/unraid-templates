# Aegis on Unraid

Two apps are in this collection:

| App | What it does | Guide |
| --- | --- | --- |
| **aegis-waf** | Stands in front of your web apps and blocks attacks | on this page |
| **aegis-ssh-mcp** | Lets an AI agent run approved commands on your Linux hosts over SSH. It has no web page. | [Aegis-SSH-MCP on Unraid](https://github.com/nextgridit-team/Aegis-SSH-MCP/blob/main/docs/unraid.md) |

## Aegis WAF

[Aegis](https://github.com/nextgridit-team/Aegis-WAF) stands in front of your web apps and blocks attacks before they reach them.

> **Beta.** The template is tested with Docker, but not yet on a real Unraid server. If you try it, please [tell us how it went](https://github.com/nextgridit-team/Aegis-WAF/issues).

This is the short version. The [full guide](https://github.com/nextgridit-team/Aegis-WAF/blob/main/docs/unraid.md) also covers certificates, restoring a backup and removing Aegis.

## Before you start

You need about 15 minutes, 1 GB of free memory and Docker turned on. Pick a long database password and keep it in your password manager.

## 1. Make a private network

The database and Aegis talk to each other on their own network, so the database is never open to the rest of your home. Open the Unraid terminal (the `>_` icon) and run this once:

```sh
docker network create aegis
```

Then go to **Settings → Docker**, turn on **Advanced View**, and set **Preserve user defined networks** to **Yes**. Docker has to be stopped to change it.

## 2. Install the database

In **Apps**, search for **postgresql 18** and install it with these settings:

| Setting | Value |
| --- | --- |
| Name | `aegis-db` |
| Network Type | `aegis` |
| `POSTGRES_USER` | `aegis_waf` |
| `POSTGRES_PASSWORD` | the password you picked |
| `POSTGRES_DB` | `aegis_waf` |
| Port 5432 | remove this entry, Aegis does not need it |

## 3. Install Aegis

In **Apps**, search for **aegis-waf**. Set **Network Type** to `aegis`, type the same database password, and click **Apply**. If a port is already in use, choose another number.

## 4. Open the dashboard

1. Click the Aegis icon, then **WebUI**.
2. Your browser warns about the certificate. That is expected: Aegis made its own, and your browser does not know it yet. Continue to the page.
3. Type the setup code. It is in the file `bootstrap_secret` in your `appdata/aegis-waf` folder.
4. Create your account.

## 5. Protect your first app

Follow [the first application guide](https://github.com/nextgridit-team/Aegis-WAF#readme). Start in **watch** mode: Aegis shows what it would block, but lets everything through. Turn on blocking when the list looks right.

To let visitors in from outside, forward these ports on your router to your Unraid server:

| From the internet | To your server |
| --- | --- |
| 443 | 18443 |
| 80 | 1880 |

**Never forward the dashboard port (9090).** Use a VPN to reach it from outside.

## Updates and backups

- **Update** from the Docker page, like any other app. Make a backup first. You get the newest version (`latest`); [the guide](https://github.com/nextgridit-team/Aegis-WAF/blob/main/docs/unraid.md#choose-finished-releases) shows how to take only finished releases.
- **Back up both parts together**, with both containers stopped: the `appdata/aegis-waf` folder and the database. The folder holds the key that unlocks saved certificates and passwords.

## Help

[Tell us what went wrong or what was confusing](https://github.com/nextgridit-team/Aegis-WAF/issues). It helps the next person too.
