<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/namig7/vermicelli/master/static/guide/dark/overview.webp">
    <img src="https://raw.githubusercontent.com/namig7/vermicelli/master/static/guide/light/overview.webp" width="880" alt="The Vermicelli overview">
  </picture>
</p>

**Vermicelli is a self-hosted release control room for teams that ship many applications.** It numbers every release, checks what each environment actually runs and whether it is healthy, and shows who changed what along the way.

This wiki describes version 3. It is a short guide; the [documentation](https://namig7.github.io/vermicelli/docs.html) covers every page in English, Spanish and Russian, and is also inside the app.

## Start here

1. [Installation](2.-Installation): Docker, Compose, Kubernetes or systemd.
2. [Web UI](3.-WEB-UI): what is on each page.
3. [CI/CD integration](4.-CICD-Integration): release from GitHub Actions, GitLab CI or Bitbucket Pipelines.
4. [API](5.-API): the calls behind it.

## The main ideas

| Term | Meaning |
| --- | --- |
| **Application** | One deployable thing (a service, an app, a site) with its own version history |
| **Version** | One release, such as `2.3.0`, with notes, an author, a time and an optional commit |
| **Project** | A group of applications. Access given on a project covers every application in it |
| **Increment** | A named API key that lets one CI pipeline release new versions of one application |
| **Deployment** | One place where an application runs. Vermicelli reads its version and checks its health |

## Coming from version 2

- Back up the database before you upgrade. Migrations run on start.
- CI uses an increment's **API key**. The username, password and JWT token are gone: see [CI/CD integration](4.-CICD-Integration).
- The `USERS` and `JWT_SECRET_KEY` variables are no longer used. The first visit opens a setup wizard that creates the administrator.

## Links

[Website](https://namig7.github.io/vermicelli/) · [Docker Hub](https://hub.docker.com/r/namigg/vermicelli) · [Releases](https://github.com/namig7/vermicelli/releases) · [Changelog](https://github.com/namig7/vermicelli/blob/master/CHANGELOG.md) · [Report an issue](https://github.com/namig7/vermicelli/issues)
