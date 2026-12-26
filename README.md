<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-night.svg" />
  <img src="assets/banner-dawn.svg" width="100%" alt="Muhammad Uzaif, full-stack developer. An illustration of Faisal Mosque below the Margalla Hills in Islamabad." />
</picture>

<p align="center">
  <a href="https://portfolio-pi-snowy-21.vercel.app/"><img src="assets/links/portfolio.svg" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/muhammad-uzaif-1ba414387"><img src="assets/links/linkedin.svg" alt="LinkedIn" /></a>
  <a href="mailto:malikuzaif789@gmail.com"><img src="assets/links/email.svg" alt="Email" /></a>
</p>

I'm a Software Engineering student at **Air University, Islamabad**, living in Rawalpindi. I started with the MERN stack and now take projects all the way to production: TypeScript, containers, CI and AWS. In June 2026 I was a Frontend Development Intern at SincaAI.

Right now I'm building **[DevMirror](https://github.com/MuhammadUzaif30/DevMirror)**, which maps how the files in a codebase connect.

## Highlights

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rollback-dark.svg" />
  <img src="assets/rollback-light.svg" width="100%" alt="264 of 264 visitor requests succeeded while AWS rolled back a broken release. The alarm fired after about 6 minutes, and the old version was fully back about 90 seconds later." />
</picture>

<br />

- **I broke my own release to see what would happen.** AWS put the old version back in about 8 minutes, and no visitor request failed. [How the deploy works](https://github.com/MuhammadUzaif30/aurelia-estates#how-a-deploy-works)
- **My cloud bill turns itself off.** Staging costs about $0.17 an hour, takes a database snapshot and destroys itself after 4 hours. Left running, it would cost about $120 a month.
- **No AWS keys stored in GitHub.** Aurelia's workflows get short-lived credentials through OIDC instead.
- **I open code I don't trust, carefully.** DevMirror reads strangers' repositories in a container with no network and no secrets, and stops any file that takes over 2 seconds to parse.
- **You can use my work today.** [Thumblify](https://thumblify.duckdns.org) is live, with Google sign-in and AI image generation.

## Featured projects

### [Aurelia Estates](https://github.com/MuhammadUzaif30/aurelia-estates)

<a href="https://github.com/MuhammadUzaif30/aurelia-estates"><img src="assets/aurelia.webp" width="100%" alt="Aurelia Estates home page: a modern villa at dusk under the line Extraordinary homes, quietly found" /></a>

A real-estate site for a fictional Islamabad agency, with 3D map search, 360° tours and a full admin panel. Terraform builds its AWS infrastructure, and blue/green deploys roll back by themselves.

`Next.js 16` `React 19` `Three.js` `PostgreSQL` `Prisma` `ECS Fargate` `Terraform` `Playwright`

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MuhammadUzaif30/DevMirror"><img src="assets/devmirror.svg" width="100%" alt="Import graph of DevMirror's own analysis module" /></a>
<h3><a href="https://github.com/MuhammadUzaif30/DevMirror">DevMirror</a></h3>
Give it a public GitHub repository and it finds the files, functions and classes inside. Imports, calls and routes are next. The picture is its own analysis module.
<br /><br />
<code>TypeScript</code> <code>React</code> <code>Express</code> <code>PostgreSQL</code> <code>Redis</code> <code>BullMQ</code>
</td>
<td width="50%" valign="top">
<a href="https://thumblify.duckdns.org"><img src="assets/thumblify.webp" width="100%" alt="Thumblify home page: AI thumbnail generator for your videos" /></a>
<h3><a href="https://github.com/MuhammadUzaif30/thumbify">Thumblify</a></h3>
Describe a video, pick a style and get a YouTube thumbnail in seconds. Runs on AWS EC2 with automatic HTTPS. <a href="https://thumblify.duckdns.org">Try it live</a>.
<br /><br />
<code>React 19</code> <code>Express 5</code> <code>MongoDB</code> <code>Workers AI</code> <code>Stripe</code> <code>Docker</code>
</td>
</tr>
</table>

### Also built

| Project | What it does | Built with |
| --- | --- | --- |
| [Team Issue Tracker](https://github.com/MuhammadUzaif30/Project_Manager) | Organizations, roles, projects and issues that update live for everyone | React, Express, MongoDB, Socket.IO, Jest |
| [Sync Music Player](https://github.com/MuhammadUzaif30/Reacr-Music-Player) | Join a room and control the same music from any device | React, Express, Socket.IO |
| [Real-Time Chat](https://github.com/MuhammadUzaif30/Chat-app-socket) | Instant messaging with saved history and JWT sign-in | React, Express, MongoDB, Socket.IO |
| [Netflix Clone](https://github.com/MuhammadUzaif30/Netflix-Clone) | Streaming-style app with trailers, search history and protected routes | React, Express, MongoDB, TMDB API |

## Tech stack

**Languages**

<p>
  <img src="assets/stack/typescript.svg" width="68" alt="TypeScript" title="TypeScript" />
  <img src="assets/stack/javascript.svg" width="68" alt="JavaScript" title="JavaScript" />
  <img src="assets/stack/python.svg" width="68" alt="Python" title="Python" />
  <img src="assets/stack/cplusplus.svg" width="68" alt="C++" title="C++" />
</p>

**Frontend**

<p>
  <img src="assets/stack/react.svg" width="68" alt="React" title="React" />
  <img src="assets/stack/nextdotjs.svg" width="68" alt="Next.js" title="Next.js" />
  <img src="assets/stack/tailwindcss.svg" width="68" alt="Tailwind CSS" title="Tailwind CSS" />
  <img src="assets/stack/threedotjs.svg" width="68" alt="Three.js" title="Three.js" />
  <img src="assets/stack/greensock.svg" width="68" alt="GSAP" title="GSAP" />
  <img src="assets/stack/vite.svg" width="68" alt="Vite" title="Vite" />
  <img src="assets/stack/reactquery.svg" width="68" alt="TanStack Query" title="TanStack Query" />
</p>

**Backend and data**

<p>
  <img src="assets/stack/nodedotjs.svg" width="68" alt="Node.js" title="Node.js" />
  <img src="assets/stack/express.svg" width="68" alt="Express" title="Express" />
  <img src="assets/stack/socketdotio.svg" width="68" alt="Socket.IO" title="Socket.IO" />
  <img src="assets/stack/zod.svg" width="68" alt="Zod" title="Zod" />
  <img src="assets/stack/postgresql.svg" width="68" alt="PostgreSQL" title="PostgreSQL" />
  <img src="assets/stack/mongodb.svg" width="68" alt="MongoDB" title="MongoDB" />
  <img src="assets/stack/redis.svg" width="68" alt="Redis" title="Redis" />
  <img src="assets/stack/prisma.svg" width="68" alt="Prisma" title="Prisma" />
</p>

**Cloud and delivery**

<p>
  <img src="assets/stack/amazonwebservices.svg" width="68" alt="AWS" title="AWS" />
  <img src="assets/stack/docker.svg" width="68" alt="Docker" title="Docker" />
  <img src="assets/stack/terraform.svg" width="68" alt="Terraform" title="Terraform" />
  <img src="assets/stack/githubactions.svg" width="68" alt="GitHub Actions" title="GitHub Actions" />
  <img src="assets/stack/caddy.svg" width="68" alt="Caddy" title="Caddy" />
  <img src="assets/stack/cloudflare.svg" width="68" alt="Cloudflare" title="Cloudflare" />
  <img src="assets/stack/linux.svg" width="68" alt="Linux" title="Linux" />
</p>

**Testing, payments and tools**

<p>
  <img src="assets/stack/vitest.svg" width="68" alt="Vitest" title="Vitest" />
  <img src="assets/stack/jest.svg" width="68" alt="Jest" title="Jest" />
  <img src="assets/stack/stripe.svg" width="68" alt="Stripe" title="Stripe" />
  <img src="assets/stack/git.svg" width="68" alt="Git" title="Git" />
  <img src="assets/stack/figma.svg" width="68" alt="Figma" title="Figma" />
  <img src="assets/stack/jira.svg" width="68" alt="Jira" title="Jira" />
</p>

## Bugs I only met in production

Everything worked on my machine. Then I used a real AWS account.

<details>
<summary><b>The app restarted every few minutes, but the load balancer called it healthy</b></summary>
<br />

Fargate sets `HOSTNAME`, so Next.js stopped listening on `127.0.0.1`, which is where the container's health check was looking. [See the fix](https://github.com/MuhammadUzaif30/aurelia-estates/pull/36)
</details>

<details>
<summary><b>Every email was refused, though the IAM simulator had allowed it</b></summary>
<br />

The policy used a tag condition that SES doesn't support for sending. It's now limited by sender address. [See the fix](https://github.com/MuhammadUzaif30/aurelia-estates/pull/39)
</details>

<details>
<summary><b>The budget alert could never fire</b></summary>
<br />

AWS credits counted as negative spending, so the budget always read $0. [See the fix](https://github.com/MuhammadUzaif30/aurelia-estates/pull/44)
</details>

<details>
<summary><b>The hourly cost guard never ran</b></summary>
<br />

GitHub's schedule didn't fire once in 2.4 hours. The guard now starts its own next run. [See the fix](https://github.com/MuhammadUzaif30/aurelia-estates/pull/52)
</details>

<br />

<p align="center"><sub>The banner is Faisal Mosque, Islamabad. Switch GitHub between light and dark mode to see the sun rise.</sub></p>
