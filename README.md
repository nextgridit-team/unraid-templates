# Aegis on Unraid

[Aegis](https://github.com/nextgridit-team/Aegis-WAF) stands in front of your web apps and blocks attacks before they reach them.

> **Not ready yet.** This template needs changes in Aegis that are still being built ([#911](https://github.com/nextgridit-team/Aegis-WAF/issues/911)). Do not install from it until this note is gone.

## Before you start

You need about 15 minutes, 1 GB of free memory and Docker turned on. Pick a long database password (letters and numbers) and keep it in your password manager.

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
3. Type the setup code. It is in a file in your `appdata/aegis-waf` folder.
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

- **Update** from the Docker page, like any other app. Make a backup first.
- **Back up both parts together:** the `appdata/aegis-waf` folder and the database. The folder holds the key that unlocks saved certificates and passwords.

## Help

[Tell us what went wrong or what was confusing](https://github.com/nextgridit-team/Aegis-WAF/issues). It helps the next person too.
