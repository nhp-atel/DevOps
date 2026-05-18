# Phase 1 — Basic Docker

> Before you run a single command: this phase is about understanding **what Docker actually solves** and *feeling* those problems disappear. The commands are illustrations. If you finish this phase and can recite `docker run` flags but can't explain why anyone bothered inventing Docker, the phase failed.

---

## Part 1 — The world before Docker

To understand why Docker matters, you have to understand the pain it was invented to remove. Below are six scenes that every engineer who shipped software before ~2014 lived through. They're not historical curiosities — variants of them happen *today* whenever a team isn't using containers properly.

### Scene 1 — "It works on my machine"

You're a backend engineer. You've built a FastAPI service. It runs perfectly on your MacBook with Python 3.12. You deploy it to the staging server, which has Python 3.9 because Ops upgraded it 18 months ago and stopped there. Some dependency you used silently relies on a 3.10+ feature. The app crashes on import.

You spend three hours diagnosing this. The QA engineer is blocked. You install Python 3.12 on staging. Two weeks later, prod has a different issue — turns out staging has libpq 15 but prod has libpq 13, and your psycopg2 wheel was compiled against 15.

**The disease:** the environment your code runs in is implicit and uncontrolled. Your laptop, staging, and prod all *say* they run "Python 3.x and Postgres," but they're subtly different in ways you discover at the worst moments.

### Scene 2 — The four-hour onboarding

A new engineer joins your team. They open the README. It says:

```
1. Install Python 3.12
2. Install PostgreSQL 16 locally (brew install postgresql@16)
3. Install Redis (brew install redis)
4. Create a postgres user with these specific permissions
5. Run these SQL migrations manually
6. Install ImageMagick for thumbnail generation (good luck on M1)
7. Configure these 14 environment variables
8. Start redis-server
9. Start postgres
10. (...more)
```

It takes them four hours. Then they hit step 6 because the README is from 2023 and ImageMagick now needs an extra Homebrew tap. Someone on Slack helps them. Two days later, the next new joiner repeats the same dance.

**The disease:** "setting up the dev environment" is a manual, ad-hoc, undocumented oral tradition.

### Scene 3 — The server snowflake

You're trying to figure out why the staging server is slower than prod even though "they're configured the same." Eventually you discover that two years ago, somebody SSH'd in and `apt-get install`'d a debugging tool that left a config tweak behind. Or upgraded a kernel. Or hand-edited an nginx file. Nobody remembers. The server has *personality* — accumulated history that nobody fully understands.

If staging dies, nobody is confident they can recreate it.

**The disease:** servers are mutable. Every patch, every config change, every "quick fix" added by hand causes them to drift. Eventually they become unreproducible.

### Scene 4 — Dependency hell on shared hosts

You run two .NET services on one VM. Service A targets .NET 6. Service B targets .NET 8. Or one needs OpenSSL 1.1, the other needs 3.0. Or you want to run Postgres 14 *and* Postgres 16 on your laptop because two projects need different versions.

You spend a Saturday fighting `update-alternatives` and side-by-side installs. It works. Sort of. Until something silently uses the wrong version.

**The disease:** processes on the same host share the same filesystem and the same libraries. Different apps with different needs collide.

### Scene 5 — The 40-step deploy

Your deploy runbook is a wiki page with forty steps. Step 23 sometimes fails. When it does, you don't know what state the server is in — half-deployed. You either roll forward (running steps 24–40 hoping it works) or you "roll back" by manually undoing 1–22, except step 8 wrote a file that's now hard to remove.

Deploys take two engineers and 90 minutes. They happen on Tuesday afternoons because everyone's afraid to deploy on Fridays.

**The disease:** deployment is a long, manual, non-atomic sequence of mutations to a live system.

### Scene 6 — The lost previous version

Customers report a bug introduced this morning. You want to roll back. You ask: "what was the previous version even running?" Someone says "I think it was the build from last Wednesday." Where's the binary? On the build server? Has it been overwritten by the next nightly? Was it the same as what we deployed, or did somebody hand-patch staging that day?

**The disease:** there's no immutable, named, retrievable artifact for "the thing that was running yesterday."

---

## Part 2 — What Docker actually is

Docker's answer to all six diseases is one idea executed well:

> **Take everything your app needs to run — the OS layer, the runtime, the system libraries, the language runtime, the dependencies, and the app itself — and freeze it into a single, sealed, content-addressed artifact called an *image*. To run the app, you start a fresh, isolated process from that image. The image never changes. To deploy a new version, you build a new image. To roll back, you start a process from the old image.**

That's it. Everything else — Dockerfile syntax, Compose, Kubernetes — is mechanics around that one idea.

### How that idea cures each disease

| Disease | Cure |
|---|---|
| "Works on my machine" | The image *is* the environment. Dev/staging/prod all run the exact same bytes. There is no "the version of Python on this server" — Python lives inside the image. |
| Four-hour onboarding | `docker compose up`. The same image and config that runs in CI runs on the new joiner's laptop. 30 seconds. |
| Server snowflakes | Servers no longer have application config on them. They run "Docker, and that's it." Everything app-specific is in images, which are immutable. |
| Dependency hell | Each container has its own isolated filesystem and libraries. Postgres 14 and Postgres 16 coexist trivially because they're in separate containers. |
| The 40-step deploy | Deploy = `docker pull <image>:<version> && docker run`. Two commands. Either it works or it doesn't; no half-state. |
| The lost previous version | Images are tagged (usually by git commit SHA) and live in a registry. The previous version is `myapp:abc1234`, sitting there, ready to roll back to in seconds. |

### Two terms you must own

- **Image** = the frozen snapshot. Read-only. Like a class in OOP. Like a recipe.
- **Container** = a running (or stopped) process started from an image, with its own writable scratchpad layer on top. Like an instance of a class. Like a meal cooked from the recipe.

One image → many containers. The image never changes; the containers come and go.

### What Docker is *not*

- **Not a VM.** A VM virtualizes hardware and runs a full OS kernel. A container shares the host kernel and only isolates the userspace process tree, filesystem, and network. Containers boot in milliseconds; VMs in seconds. Containers are *much* lighter — you can run 50 on a laptop.
- **Not a security boundary by default.** Containers isolate but don't sandbox against a determined attacker. We'll harden this in Phase 11.
- **Not magic.** It's Linux features (namespaces, cgroups, overlay filesystems) packaged into a usable tool.

---

## Part 3 — Hands-on: feel each pain point disappear

Each exercise below is anchored to one of the six diseases. The goal is not "execute these commands." The goal is: by the end, you have *felt* what's different.

Before starting: confirm Docker is running.

```bash
docker --version
docker info | head -5
```

If `docker info` errors, start Docker Desktop.

---

### Exercise 1 — Disease cured: four-hour onboarding (Scene 2)

**The point:** before Docker, getting nginx running on your laptop meant downloading nginx, installing it, configuring it, fighting permissions, picking a port. With Docker, it's one command.

```bash
docker run -d --name web -p 8080:80 nginx:1.27-alpine
curl -i http://localhost:8080
```

You should see HTTP 200 and the nginx welcome HTML. **You just stood up a production-grade web server with zero install.**

Why we picked nginx for this exercise: it's small (~10MB image), it's something you'll actually use later in this project (Phase 9, as the reverse proxy), and it visibly proves that "an entire service" can be summoned from a single command.

What `-p 8080:80` means: publish *host* port 8080 → *container* port 80. The container is listening on 80 internally; you reach it via 8080 on your laptop. The order is `HOST:CONTAINER`. This trips up everyone.

**Look inside:**

```bash
docker exec -it web sh
```

You're now in a shell inside the container. It feels like a Linux box. It isn't really — it's the host's kernel with your view of the filesystem and processes restricted.

```bash
# inside the container:
ls /usr/share/nginx/html
ps aux                # tiny — just nginx, no init system, no cron, nothing else
exit
```

Compare to a VM, which would have hundreds of processes running. **A container is a process, not a machine.**

**Tear it down:**

```bash
docker rm -f web
```

Gone. No leftover services on your laptop. No nginx binary lingering. The disease (slow onboarding, leftover crud) is cured because containers are disposable.

---

### Exercise 2 — Disease cured: dependency hell (Scene 4)

**The point:** running two different versions of Postgres on the same machine used to be a weekend project. Now it's trivial.

```bash
docker run -d --name pg14 -p 5414:5432 -e POSTGRES_PASSWORD=devpass postgres:14-alpine
docker run -d --name pg16 -p 5416:5432 -e POSTGRES_PASSWORD=devpass postgres:16-alpine
```

Two postgres servers, side by side, totally isolated from each other and from your host. Confirm:

```bash
docker exec pg14 psql -U postgres -c 'SELECT version();'
docker exec pg16 psql -U postgres -c 'SELECT version();'
```

Different versions, same machine, zero conflict. **This is the isolation property — each container has its own filesystem, its own libraries, its own everything.**

Clean up:

```bash
docker rm -f pg14 pg16
```

If your laptop is on M-series Apple Silicon and you'd had to install postgres 14 and 16 the old way (homebrew formulas), you'd have hated me. Docker doesn't care.

---

### Exercise 3 — Disease cured: "works on my machine" (Scene 1) + foreshadowing Scene 6

**The point:** the image *is* the environment. If a colleague pulls the same image, they get the byte-identical setup.

```bash
docker pull postgres:16-alpine
docker image inspect postgres:16-alpine | grep -i digest
```

That `Digest` is a SHA256 of the image content. **Two different machines pulling `postgres:16-alpine` get the exact same bytes, identifiable by that digest.** When we get to production (Phase 7), we pin to digests so we *prove* the artifact running in prod is the same one that passed CI.

This is also Scene 6's cure in miniature: every image version is content-addressable and persistent. The "previous version" is never lost — it's a digest, sitting in a registry.

---

### Exercise 4 — Demonstrating ephemerality (and why volumes exist — Phase 4 preview)

**The point:** the container's filesystem is *not* a place to store anything you care about. Understanding why is what motivates volumes.

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=devpass -e POSTGRES_DB=devdeck postgres:16-alpine

# wait a few seconds for it to initialize, then:
docker exec -it pg psql -U postgres -d devdeck
```

You're now in psql, inside the container. Create some data:

```sql
CREATE TABLE bookmarks (id serial primary key, url text);
INSERT INTO bookmarks (url) VALUES ('https://anthropic.com');
SELECT * FROM bookmarks;
\q
```

Now destroy the container and start a fresh one:

```bash
docker rm -f pg
docker run -d --name pg -e POSTGRES_PASSWORD=devpass -e POSTGRES_DB=devdeck postgres:16-alpine
docker exec -it pg psql -U postgres -d devdeck -c '\dt'
```

**Empty.** Your table is gone. The data lived inside the container's writable layer, and when you killed the container, that layer was deleted.

This is by design — containers are meant to be cattle, not pets. But it means: anywhere your app stores data it cares about (databases, uploaded files), you *must* put it on a **volume** so it outlives any individual container. Phase 4 is entirely about this.

Now you understand *why* the next chapter exists, not just *what* it covers.

Clean up:

```bash
docker rm -f pg
```

---

### Exercise 5 — Demonstrating service composition (foreshadowing microservices)

**The point:** real applications are multiple services that talk to each other. Docker's networking model makes "service A reaches service B by name" trivial. This is the foundation of every multi-service architecture.

**Step A — create a network:**

```bash
docker network create devdeck-net
```

Think of a Docker network as a private LAN that only the containers on it can see.

**Step B — run postgres on it, with NO published port:**

```bash
docker run -d \
  --name pg \
  --network devdeck-net \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_DB=devdeck \
  postgres:16-alpine
```

No `-p`. **Postgres is reachable from inside the network only.** This is what you want in production: the database should never be exposed to the internet. The API talks to it on a private network.

**Step C — connect from a temporary client container on the same network:**

```bash
docker run --rm -it \
  --network devdeck-net \
  postgres:16-alpine \
  psql -h pg -U postgres -d devdeck
```

Notice the magic: `-h pg`. The hostname `pg` resolved to postgres's container via Docker's built-in DNS. No IP address. **This is exactly the model that Docker Compose, Kubernetes Services, and service meshes all build on.**

In psql:

```sql
SELECT current_database(), current_user;
\q
```

**Step D — prove the database is NOT reachable from your laptop:**

```bash
psql -h localhost -U postgres -d devdeck
# (or just) telnet localhost 5432
```

Connection refused — there's no published port. Only services *inside* `devdeck-net` can reach postgres. This is the security posture you want.

Clean up:

```bash
docker rm -f pg
docker network rm devdeck-net
```

---

## Part 4 — The mental shift, in one paragraph

Before Docker, your unit of deployment was "this server." You configured it, mutated it, and prayed it didn't drift. After Docker, your unit of deployment is "this image" — an immutable artifact, versioned and identifiable, that runs identically anywhere. Servers become disposable substrate; images are the thing you actually care about. Every concept in the rest of this roadmap — Compose, registries, CI/CD, Kubernetes — is mechanics for producing, storing, and running these images at scale.

If that paragraph feels intuitive after the exercises, Phase 1 worked.

---

## Self-check — answer these *as if explaining to a teammate*

1. Pick two of the six "diseases" and describe — in your own words — how an image+container model cures each.
2. Why is it correct to say "a container is a process, not a machine"?
3. Why did your `bookmarks` table disappear when you removed the postgres container? What does that tell you about where production data has to live?
4. In Exercise 5, why did `psql -h pg` work from the client container but `psql -h localhost` fail from your laptop?
5. If you and a colleague both run `docker pull postgres:16-alpine` today, can you guarantee you got the same bytes? How would you prove it?
6. Why is "the image" the unit of deployment, instead of "the server"?

---

## Common beginner mistakes (so you avoid them)

- **Confusing `docker run` (creates a new container) with `docker start` (starts an existing stopped one).** This is how you accumulate 30 zombie containers in a week.
- **Using `:latest` tags.** It's a moving target — what `:latest` means tomorrow isn't what it means today. Always pin to a version (or, in prod, a digest).
- **Treating the container as persistent storage.** Anything inside the container that you'd be sad to lose belongs on a volume.
- **Exposing database ports to the host in production.** That makes postgres internet-reachable. In dev it's convenient; in prod it's how databases get pwned.
- **Editing files inside running containers with `docker exec`.** This works, but the change vanishes on container removal. Production fix = new image, not `exec`.

---

## When you're ready

Reply with **"phase 1 done"** and one sentence on which exercise made the biggest concept click for you. We'll mark it complete and move to Phase 2, where you build your first real Dockerfile for the DevDeck FastAPI backend.

If something didn't make sense — say so. The whole point of going phase by phase is to catch confusion early.
