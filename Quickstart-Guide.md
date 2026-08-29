This guide assumes you have a moderate understanding of how to use a command-line environment, and how to forward ports on your router if you wish to make your server available over the Internet (which you almost certainly do, unless you're all on the same network in which case why don't you just use a physical set of Cards Against Humanity?).

## Docker (recommended)

The maintained, documented way to run this fork is Docker Compose, with Postgres as the database, behind a reverse proxy. See [DEPLOYMENT.md](https://github.com/MrAdder/PretendYoureXyzzy/blob/master/DEPLOYMENT.md) in the repo for the full walkthrough (env file, `build.properties`, `docker compose build && up`, updating, troubleshooting). This is the path to use for anything you'll actually leave running.

## Manual build (local development)

If you're hacking on the code rather than deploying it, you can still run it directly with Maven.

Prerequisites:
* Java 25 JDK (the current LTS): https://adoptium.net/temurin/releases/?version=25
* Maven: http://maven.apache.org/download.cgi
 * Windows setup tips: http://maven.apache.org/guides/getting-started/windows-prerequisites.html
* Source code: `git clone https://github.com/MrAdder/PretendYoureXyzzy.git` (a `git clone` rather than a zip download -- the build reads the current commit from `.git` for its version string)

In the cloned directory, copy `build.properties.example` to `build.properties`. The defaults point at Postgres; for a quick local run without standing up a database, comment out the Postgres `hibernate.*` block and uncomment the SQLite one instead (see the comments in the file) -- the repo ships a pre-seeded `pyx.sqlite` with the card catalog already loaded, so there's nothing further to set up.

Then run:

```sh
mvn clean package war:exploded jetty:run -Dmaven.buildNumber.doCheck=false -Dmaven.buildNumber.doUpdate=false
```

The two `-D` flags skip a Maven plugin step that otherwise tries to check/pull against this repo's own git remote on every build; without them you'll likely hit an "unknown revision" or permission error unless you have push access configured locally.

Open http://localhost:8080/game.jsp. You're done.

I'm not presently able to help with situation-specific setup.
