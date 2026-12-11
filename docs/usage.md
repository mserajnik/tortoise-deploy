# Usage

To run Tortoise-WoW, you choose Docker images for a variant, extract the client
data, and start the server with Docker Compose. Later, you update it to get the
latest Tortoise-WoW changes. The sections below describe each step, and other
tasks such as creating accounts, making backups, and accessing the databases.
The [Docker Compose reference](compose.md) describes each setting in your
`compose.yaml`.

## Choosing images

### Variants

tortoise-deploy builds three variants from the same Tortoise-WoW commit, the
tip of the `main` branch. `modules` contains `base`, and `modules-bots`
contains `modules`.

| Variant        | Server image                                     | Database image                                     |
| -------------- | ------------------------------------------------ | -------------------------------------------------- |
| `base`         | `ghcr.io/mserajnik/tortoise-server:base`         | `ghcr.io/mserajnik/tortoise-database:base`         |
| `modules`      | `ghcr.io/mserajnik/tortoise-server:modules`      | `ghcr.io/mserajnik/tortoise-database:modules`      |
| `modules-bots` | `ghcr.io/mserajnik/tortoise-server:modules-bots` | `ghcr.io/mserajnik/tortoise-database:modules-bots` |

`base` contains Tortoise-WoW alone. `modules` adds a curated set of modules
from [Tortoise-WoW's module system][tortoise-wow-modules]:

| Module                               | Enabled by default |
| ------------------------------------ | ------------------ |
| [tw-mod-autoscale][tw-mod-autoscale] | No                 |
| [tw-mod-leech][tw-mod-leech]         | No                 |

`modules-bots` adds [TortoiseBots][tortoisebots] to that set, a Playerbot
module. It can add computer-controlled players to the world that level, quest,
group up, run dungeons, and trade in the auction house.

| Module                       | Enabled by default |
| ---------------------------- | ------------------ |
| [TortoiseBots][tortoisebots] | No                 |

Each module has its own configuration file under `config/modules/` or
`config/modules-bots/`. The server reads them after `config/mangosd.conf`, so
an option in a module's file overrides its value in your `mangosd.conf`.
TortoiseBots reads two files: `tortoise_bots.conf` contains the module's own
options, which work as they are, and `aiplayerbot.conf` contains the bot
behavior. With the example `aiplayerbot.conf`, the module is on and, among
other things, a large number of random bots spawn, so adjust the file to your
hardware and to your desired setup.
[TortoiseBots' documentation][tortoisebots-docs] describes what the module can
do and how to set it up. tortoise-deploy leaves out the optional TortoiseBots
tools, such as the observability dashboard. tortoise-deploy builds TortoiseBots
from [an unmodified GitHub mirror][tortoisebots-mirror] of its repository,
because the workflow tooling it uses currently supports only GitHub
repositories as sources.

If a module's configuration file is missing, the `mangosd` service stops before
the server starts, tells you which file, and explains how to fix it. An update
can add modules to your variant, each with one or more configuration files, or
a configuration file to a module you already run. In such cases, the
[breaking changes documentation](breaking-changes.md) lists every new
configuration file.

> [!WARNING]
> Switching an existing installation to another variant is untested and
> unsupported, and it may stop working at any time. If you try it anyway:
> `base` and `modules` use the same databases today, so a switch between them
> should work in both directions. A switch from `base` or `modules` to
> `modules-bots` should work as well. `modules-bots` adds its own migrations to
> the databases, so a switch from `modules-bots` back to `base` or `modules`
> needs manual database edits, if it works at all.

### Pinning a specific Tortoise-WoW commit

Each image also has a tag with its variant and the full Tortoise-WoW commit it
contains, such as
`ghcr.io/mserajnik/tortoise-server:base-5fafe43b576116c3aecde435c41c87a47864f943`.
Use such tags to pin your installation to a specific commit. You have to give
the server and the database image the same commit, so the code and the data
match. The `mangosd` service applies new migrations when it starts, so an image
older than those you ran before cannot work with the databases.

Since the Docker images are generally built only once a day, there is likely no
build for every single Tortoise-WoW commit. Older images are deleted
automatically after 14 days, so do not rely on the registry keeping a specific
image after you first pulled it. If you need images based on a specific
Tortoise-WoW commit, you can build them yourself. The registry lists the
current [server images][image-tortoise-server-versions] and
[database images][image-tortoise-database-versions].

## Extracting the client data

The server needs data extracted from the game client for handling movement and
line of sight.

> [!WARNING]
> Tortoise-WoW targets an unmodified copy of the final Turtle WoW client
> `1.18.1.7272` with the 2026-04-12 hotfixes. Data extracted from any other
> version causes gameplay problems that look like Tortoise-WoW bugs.
> tortoise-deploy stops the extraction when it detects another client version,
> and refuses to start the server with such data in place.

Copy the contents of your client directory into `storage/mangosd/client-data/`.
Then, to extract the data, run:

```sh
docker compose run --rm extract-client-data
```

The command runs the image of the `mangosd` service as its user (see the
[`extract-client-data` section](compose.md#extract-client-data)).

The extraction writes the data into `storage/mangosd/extracted-data/` and can
take many hours. It prints some notices and errors while it runs that are
normal as long as the command does not end with an error. If the data does not
match the supported client version, it stops within the first minutes.

If you already have extracted data from another source, put it into
`storage/mangosd/extracted-data/` and verify it, as the
[verifying extracted data section](#verifying-extracted-data) describes. You
can then skip the extraction.

You may want to extract again when Tortoise-WoW improves the extractors in some
way. To do so, run the same command. It asks before it overwrites the old data.
To skip the question, add `--force` at the end of the command.

### Verifying extracted data

An extraction checks the data it produces on its own. To check data you
extracted earlier or got from another source, run:

```sh
docker compose run --rm verify-client-data
```

## Anticheat and Warden

The images are built without anticheat support, which covers Warden and the
movement-based checks. Whether a future image adds anticheat support is not
decided.

## Running Tortoise-WoW

To start Tortoise-WoW, run:

```sh
docker compose up -d
```

The first start takes longer, because it creates the databases. When you use
the `modules-bots` variant, the `mangosd` service also builds the travel map
for the bots whenever the world database does not contain it yet. That can take
around half an hour, depending on the hardware.

> [!WARNING]
> Do not interrupt the first start. If it stops early and the `database`
> service then fails to start, remove the database volume with
> `docker compose down -v`, and run `docker compose up -d` again.

To follow the server output, run:

```sh
docker compose logs -f mangosd
```

The server is ready when it prints `World server is up and running!`.

To stop Tortoise-WoW, run:

```sh
docker compose down
```

## Accounts

To create an account, attach to the server console once the server is ready:

```sh
docker compose attach mangosd
```

Then create the account and give it an account level:

```text
account create <account-name> <password>
account set gmlevel <account-name> <level>
```

| Level | Type                                                     |
| ----- | -------------------------------------------------------- |
| `0`   | Player                                                   |
| `1`   | Observer                                                 |
| `2`   | Moderator                                                |
| `3`   | Developer                                                |
| `4`   | Administrator                                            |
| `5`   | SigmaChad, Tortoise-WoW's name for a super administrator |

To leave the console again, press <kbd>Ctrl</kbd>+<kbd>P</kbd> and then
<kbd>Ctrl</kbd>+<kbd>Q</kbd>. You can then log in with the account you created.

> [!NOTE]
> A level above `0` grants Game Master permissions, and characters on such an
> account behave like Game Master characters: they start at level 60 on GM
> Island, among other things. The `GM.*` options in your `config/mangosd.conf`
> adjust some of it. These characters are also invulnerable to damage.
> `.god off` turns that off until the next login, and there is no option to
> turn it off permanently. For regular play, use a level `0` account.

## Connecting a client

The game client reads the address of the login server from `realmlist.wtf` in
the client directory. To play on the host itself, set it to:

```text
set realmlist 127.0.0.1
```

To connect from another machine, use the host's LAN address, WAN address, or
domain name instead. Set `TORTOISE_REALMLIST_ADDRESS` in your `compose.yaml` to
the same address, because the client receives the address of the world server
from the realm list.

## Updating

To update, pull the new images and check them:

```sh
docker compose pull
docker compose run --rm check-deploy-version
```

When the new images need configuration adjustments due to a
[breaking change](breaking-changes.md), the check fails and shows the version
they expect. Make those adjustments first. The `check-deploy-version` service
reads only `TORTOISE_DEPLOY_VERSION` of the `mangosd` service. The `database`,
`realmd`, and `mangosd` services also each check their own value when they
start, so you have to set the same number in all three.

If the check passes and prints that the variable matches, re-create the
containers:

```sh
docker compose up -d
```

If `docker compose up -d` keeps waiting for the `database` service, it has
likely halted for [migration edits](#migration-edits).

If you pinned your installation to a specific commit, the update only takes
effect once you set newer tags.

After an update, the `mangosd` service applies the new migrations when it
starts.

### Updating your clone

Update your clone of this repository regularly with `git pull`, and always
before you apply a breaking change, so you have the updated example Compose
files to compare with. Most other changes are maintenance or new Tortoise-WoW
options that you may want in your configuration.

> [!IMPORTANT]
> The relaunch replaced the history of this repository, so `git pull` fails in
> a clone from before 2026-10-04. To update such a clone once, run `git fetch`
> and then `git reset --hard origin/master` in it. That keeps your
> `compose.yaml`, `config/`, and `storage/`, which Git ignores, but discards
> any edit you made to the repository's own files. Afterwards, `git pull` works
> again.

## Migration edits

Sometimes, the developers of Tortoise-WoW or of a bundled module edit a
migration that has already been applied to one of your databases. The next time
the `mangosd` service starts, Tortoise-WoW runs such a migration again in full.
Unless the migration is safe to run more than once, this can fail or apply its
changes twice. tortoise-deploy does not rely on that behavior, which may
change, so it detects these edits and acts on them.

- For the world database, the `database` service re-creates it from the new
  image. Changes you made directly in the world database are lost, such as your
  own NPCs or `npc_vendor` edits. Keep such changes as
  [custom SQL](#custom-sql), which the `database` service runs again after the
  re-creation.
- A database with player data cannot be re-created. For such a database, the
  `database` service halts and asks you to prepare it by hand, as the next
  section describes.

The [`database` section](compose.md#database) of the Docker Compose reference
describes the two variables that control this.

### Applying changes by hand

During a halt, the `database` service prints the affected databases and the
link to the commit of each edit. Its healthcheck does not pass until you
confirm, and the `realmd` and `mangosd` services only start once it passes, so
`docker compose up -d` keeps waiting too. Read the message from a second
terminal:

```sh
docker compose logs database
```

> [!WARNING]
> The SQL you run here changes your databases directly. If something goes
> wrong, only a backup from before the update can restore them. The restore
> needs the `database` service to run normally, so confirm first, then follow
> the [restoring a backup section](#restoring-a-backup).

The `database` service waits as long as you need. To resolve the halt:

1. Open each linked commit and read its changes to the SQL files.
2. After you confirm, the `mangosd` service starts and applies each edited
   migration again. Prepare each affected database so that this gives the
   result of the new version:
   - A statement that skips something that already exists also skips the edit's
     changes to it, so apply them yourself.
   - A statement that adds or changes data may do so a second time. If it does,
     undo its first run yourself.
   - A statement that fails makes the `mangosd` service stop with an error.
     Adjust the database so that the statement can run.
   - A statement that the edit removes stays applied from the first run, so
     undo it yourself.

   If the re-run already gives the result of the new version, there is nothing
   to do.

   To open a database, run:

   ```sh
   docker compose exec database mariadb -u root -p <database>
   ```

   The password is `MARIADB_ROOT_PASSWORD` from your `compose.yaml`. The
   [MariaDB client documentation][mariadb-client] describes the client's
   commands. To leave the client, run `exit`.
3. Once you have checked every edited migration, confirm:

   ```sh
   docker compose exec database tortoise-confirm-changes
   ```

The `database` service then records the commits as applied and resumes. If the
halt lasted longer than the `start_period` of its healthcheck (24 hours in the
example Compose file), `docker compose up -d` has likely stopped with an error,
and you need to run it again to start the `realmd` and `mangosd` services.

> [!WARNING]
> The confirmation marks the listed commits as applied without checking your
> databases. If your change is wrong or incomplete, the affected database stays
> inconsistent, and Tortoise-WoW may fail to start. Matching what the commits
> do is your responsibility, and tortoise-deploy provides no further support
> for individual cases.

To stop the containers and handle the edits later, run `docker compose down`
without confirming. The `database` service halts again the next time it starts.

In a database with player data, you can ignore an edit to a migration that has
not been applied to it yet. To check, look up the migration's file name without
`.sql`:

```sh
docker compose exec database mariadb -u root -p <database> \
  -e "SELECT Name FROM migrations WHERE Name = '<file-name>'"
```

When the query returns no row, the migration has not been applied. For a
renamed migration, check its old file name. Even when every listed edit can be
ignored, you still have to confirm, as step 3 above describes.

## Custom SQL

To make your own changes to the world database, put them into `.sql` files in
`storage/database/custom-sql/`. The `database` service runs each file there in
alphabetical order every time it starts, and after a re-creation of the world
database too. So the statements have to be idempotent: running them twice has
to give the same result as running them once. The `mangosd` service applies new
migrations only after your files. If one of your files modifies data that a new
migration adds or changes, the file takes effect on that data from the next
time the `database` service starts.

## Backups

Back up the databases regularly, especially before updating. The
`database-backup` service in your `compose.yaml` does it daily once you
uncomment it (see the
[`database-backup` section](compose.md#database-backup-optional)).

> [!NOTE]
> The example Compose file leaves the world and logs databases out of the
> `database-backup` service, because most personal installations likely do not
> care enough about their contents to accept much larger backups. Apart from
> changes you make to it yourself, the `database` service can re-create the
> world database. The logs database stores what the servers log to it. To back
> up either, add `tw_world` or `tw_logs` to `DB_DUMP_INCLUDE`.

To create a backup right away, run:

```sh
docker compose run --rm -e DB_DUMP_CRON= -e DB_DUMP_ONCE=true database-backup
```

The empty `DB_DUMP_CRON` is needed, because the service cannot combine a
schedule with a one-off run.

### Restoring a backup

A restore drops and re-creates the tables of each database in the backup. To
restore a backup:

1. Stop the servers, which would otherwise read and write the tables while they
   change:

   ```sh
   docker compose stop realmd mangosd
   ```

2. Restore the backup, with its file name from `storage/database/backups/`:

   ```sh
   docker compose run --rm database-backup restore --target /backup \
     <backup-file>
   ```

3. Restart the `database` service, which writes the realm entry again, then
   start the servers:

   ```sh
   docker compose restart database
   docker compose start realmd mangosd
   ```

   If the backup is older than a migration edit, the `database` service then
   acts on the edit again, as the [migration edits section](#migration-edits)
   describes.

## Database access

Some tasks, such as managing accounts or changing the realm entry, need a
MariaDB client. The `phpmyadmin` service in your `compose.yaml` provides a
client in the browser once you uncomment it (see the
[`phpmyadmin` section](compose.md#phpmyadmin-optional)).

### Database security

Do not expose the databases to the internet, whether through a port mapping, a
phpMyAdmin instance, or anything else. If you expose them anyway, you are
responsible for securing them. tortoise-deploy does not support such a setup.

> [!CAUTION]
> The `root` user and the user from `MARIADB_USER` have full access to all
> Tortoise-WoW data, from any address.

[image-tortoise-database-versions]: https://github.com/mserajnik/tortoise-deploy/pkgs/container/tortoise-database/versions?filters%5Bversion_type%5D=tagged
[image-tortoise-server-versions]: https://github.com/mserajnik/tortoise-deploy/pkgs/container/tortoise-server/versions?filters%5Bversion_type%5D=tagged
[mariadb-client]: https://mariadb.com/docs/server/clients-and-utilities/mariadb-client/mariadb-command-line-client
[tortoise-wow-modules]: https://github.com/tortoise-wow/tortoise-wow/blob/main/modules/README.md
[tortoisebots]: https://gitlab.com/tortoisebots/TortoiseBots
[tortoisebots-docs]: https://gitlab.com/tortoisebots/TortoiseBots/-/tree/main/docs
[tortoisebots-mirror]: https://github.com/mserajnik/TortoiseBots
[tw-mod-autoscale]: https://github.com/Penqle/tw-mod-autoscale
[tw-mod-leech]: https://github.com/Penqle/tw-mod-leech
