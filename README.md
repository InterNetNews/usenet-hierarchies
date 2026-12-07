# usenet-hierarchies

> Copyright (c) 2007-2009, 2011, 2016, 2019, 2020, 2023-2024 Julien ÉLIE

This software is distributed under the MIT license.  Please see the
[License](#license) section below for more information.


## Description

You'll find in this repository two projects related to Netnews, and which are
primarily of interest to the Usenet discussion network:

- a server-side implementation of the Netnews Administration System (NAS);

- a web site to easily explore data for the administration
of hierarchies and newsgroups, that you can see running at
https://usenet.blueworldhosting.com/hierarchies/.

The web site was originally created and maintained by Julien ÉLIE at
http://usenet.trigofacile.com/hierarchies/; this repository carries it on,
ported to Python 3.


## Changes since the original

Highlights of what changed in the web site since Julien ÉLIE's last version:

- **Python 3.**  The site and its sync script run on Python 3 (tested with
3.9 and 3.13) instead of Python 2.  The generated newsgroup lists and
changelog are byte-identical to those of the Python 2 version (each line of
the ISC newsgroups file keeps its own charset, and old logs their raw
bytes), and `hierarchies.xml` holds the same data.

- **Security.**  Query parameters are fully escaped (the `see` parameter
allowed injecting HTML into links), and the install guide runs `index.py`
in a way that can never serve its source.

- **Robustness.**  Generated files are written to a temporary file and then
renamed, so the site never reads a partial file; the daily sync no longer
fails on the first day of a month, before that month's log exists; an
unknown `controlstyle` no longer causes an error; with mod_wsgi 4.9 and
Python 3.13, the Apache error log no longer gets a spurious "log object
has expired" report for every request.

- **Simpler mirroring.**  The sync script downloads directly from
ftp.isc.org (no local rsync mirror needed), `--all-logs` fetches the full
history since 2003 to seed a new mirror, and paths can be set with
environment variables.  See the [Quick Install Guide](#quick-install-guide),
which works on any Unix-like system.

- **Local hierarchies.**  A site can list hierarchies that ISC does not,
and replace what ISC says about a hierarchy, with its own `control.ctl`,
`PGPKEYS` and `newsgroups` files.  The site no longer depends on ISC either:
when ftp.isc.org cannot be reached, the daily sync keeps the copies it
downloaded last and still applies the local files, and `--no-isc` builds the
site without ISC at all.  See [Local hierarchies](#local-hierarchies).

- **New look.**  The pages look like a text-mode newsreader: a dark
"phosphor terminal" mode and a light "paper" mode, with a switch between
them (by default, the visitor's system setting applies).  The pages also
fit phone screens, and print in black on white.

- **This mirror.**  Links, the contact address and the footer point to
https://usenet.blueworldhosting.com/hierarchies/ and this repository, with
credit to the original site.


## Requirements

To run the web site (see [`website/README.md`](website/README.md) for
details):

- Python 3 (tested with 3.9 and 3.13).

- Apache 2.4 with `mod_rewrite` and `mod_wsgi` built against that same
Python 3.  (Another WSGI server works too, but the URL rewriting below is
written for Apache.)

- The Python module `unidecode`, installed for that same Python, used to
generate the ASCII list of newsgroups.

- Outgoing HTTPS access to ftp.isc.org, from which the data is downloaded
daily, and cron to schedule it.  (Without ISC, the site can run from local
files: see [Local hierarchies](#local-hierarchies).)


## Quick Install Guide

This guide works on any Unix-like system.  It was first written for
https://usenet.blueworldhosting.com/hierarchies/, which runs on SmartOS with
pkgsrc; the commands use only standard tools, and what differs between
systems is in the table of step 1.

### Choose your locations

The steps below use these names.  Set them in your shell before running the
commands (the values are examples; any paths work):

```sh
WEB_DIR=/var/www/usenet/hierarchies      # served at https://<your site>/hierarchies/
DATA_DIR=$WEB_DIR/data                   # generated data, served at /hierarchies/data/ (keep it here)
APP_DIR=/opt/usenet-hierarchies          # library and sync script, not served
SYNC_USER=hiersync                       # unprivileged account running the daily sync
WEB_USER=www-data                        # the account your web server runs as (step 1)
PYTHON=/usr/bin/python3                  # the Python 3 that mod_wsgi is built for
SITE=https://usenet.example.org          # your site, without trailing slash
```

`DATA_DIR` must be readable by the web server and writable only by
`SYNC_USER`, so that neither root nor the web server writes the data
fetched from the Internet.

### 1. Install the packages

Install `mod_wsgi` and `unidecode` for the Python 3 you set as `PYTHON`:

| System | Packages | `WEB_USER` | Enabling Apache modules |
| ------ | -------- | ---------- | ----------------------- |
| Debian, Ubuntu | `apt install apache2 libapache2-mod-wsgi-py3 python3-unidecode` | `www-data` | `a2enmod wsgi rewrite` (then omit `LoadModule` in step 4) |
| RHEL, AlmaLinux, Rocky | `dnf install httpd python3-mod_wsgi python3-unidecode` (the latter from EPEL) | `apache` | the package loads `mod_wsgi`; `mod_rewrite` is on by default |
| SmartOS, pkgsrc | `pkgin install apache py313-ap24-mod_wsgi py313-Unidecode` | `www` | `LoadModule` lines as in step 4 |
| Any, with pip | `$PYTHON -m pip install mod_wsgi unidecode` (needs the Apache development files) | your Apache's `User` | `mod_wsgi-express module-config`, installed with it, prints the `LoadModule` line to use |

Check that `unidecode` is installed for the right Python:

```sh
$PYTHON -c 'import unidecode; print("ok")'
```

### 2. Create the sync account

Create an unprivileged account with no login password, for example:

```sh
useradd --system --user-group --home-dir "$APP_DIR" --shell /bin/sh "$SYNC_USER"   # Linux
```

On illumos (SmartOS, OmniOS), create a group and the user with `groupadd` and
`useradd -g`, then run `passwd -N "$SYNC_USER"`: cron there refuses the jobs
of a *locked* account, and `-N` sets "no password" instead (the account still
cannot log in with a password).  On FreeBSD, use `pw useradd`.

### 3. Install the files

From a checkout of this repository:

```sh
mkdir -p "$WEB_DIR" "$DATA_DIR/isc/LOGS" "$APP_DIR/lib" "$APP_DIR/scripts"
cp website/index.py website/style.css website/favicon.ico "$WEB_DIR/"
cp website/lib/libusenet_hierarchies.py "$APP_DIR/lib/"
cp website/scripts/sync_usenet_hierarchies.py "$APP_DIR/scripts/"
cp website/data/* "$DATA_DIR/"
chown -R "$SYNC_USER" "$DATA_DIR"
chmod -R u=rwX,go=rX "$WEB_DIR" "$APP_DIR"
```

`hierarchy-notes.txt` is maintained by hand in this repository rather than
downloaded, so copy it to `DATA_DIR` again when it changes.

Then make the scripts match your locations.  The defaults are the paths of
usenet.blueworldhosting.com; change the ones that differ:

| Setting | File | Set it to |
| ------- | ---- | --------- |
| `_PATH` | `$APP_DIR/lib/libusenet_hierarchies.py` | `DATA_DIR`, with a trailing slash |
| `_LIBUSENET` | `$WEB_DIR/index.py` and `$APP_DIR/scripts/sync_usenet_hierarchies.py` | `$APP_DIR/lib` |
| `_WEBSITE` | `$WEB_DIR/index.py` | `SITE` |
| `URL_LOCAL` | `$APP_DIR/scripts/sync_usenet_hierarchies.py` | `$SITE/hierarchies/index.py` |

The sync script also accepts these as the environment variables
`USENET_HIERARCHIES_DATA`, `USENET_HIERARCHIES_LIB` and
`USENET_HIERARCHIES_URL`.  `index.py` does not: `mod_wsgi` does not pass
Apache's `SetEnv` values to `os.environ`, so edit the file.  To serve the site
somewhere other than `/hierarchies/`, also change `_SUBDIR`, `_STYLE` and
`_FAVICON` in `index.py`, and the paths in the rules of step 4.  The name
shown in the title bar and browser tab of every page is `_SITE_NAME` in
`index.py`.

### 4. Configure Apache

The rules of `website/.htaccess` are given here for the server
configuration, which works whether or not `AllowOverride` is enabled.  Put
this at the server level (for example in a file under `conf.d/` or
`conf-available/`), with the `Define` values set to your locations; Apache
2.4 substitutes `${NAME}` everywhere afterwards:

```apache
Define HIER_WEB_DIR  /var/www/usenet/hierarchies
Define HIER_APP_DIR  /opt/usenet-hierarchies
Define HIER_WEB_USER www-data

# Omit if your system enables the module for you (step 1).
LoadModule wsgi_module /path/to/mod_wsgi.so

# Daemon mode keeps Python out of the Apache worker processes; mod_wsgi
# reloads the application by itself when index.py changes.
WSGIRestrictEmbedded On
WSGIDaemonProcess hierarchies user=${HIER_WEB_USER} group=${HIER_WEB_USER} processes=2 threads=4 display-name=%{GROUP} python-path=${HIER_APP_DIR}/lib

<Directory "${HIER_WEB_DIR}">
    Options FollowSymLinks
    Require all granted
    AddDefaultCharset utf-8
    WSGIProcessGroup hierarchies
    WSGIApplicationGroup %{GLOBAL}
    # Run index.py however a request reaches it, never serve its source.
    <Files "index.py">
        SetHandler wsgi-script
        Options +ExecCGI
    </Files>
</Directory>
<Directory "${HIER_WEB_DIR}/data">
    # "Full files are also available" links here.
    Options Indexes
    AddCharset utf-8 .utf8
    IndexIgnore *.tmp
</Directory>
```

If the group of `WEB_USER` has another name, change `group=`.  Then, in the
`VirtualHost` serving your site:

```apache
# Only if HIER_WEB_DIR is not hierarchies/ under the DocumentRoot:
Alias /hierarchies/ "${HIER_WEB_DIR}/"

RewriteEngine on
RewriteRule "^/hierarchies$" "/hierarchies/" [R=permanent,L]
RewriteRule "^/hierarchies/data/" - [L]
RewriteRule "^/hierarchies/$" "/hierarchies/index.py" [PT,L]
RewriteRule "^/hierarchies/([^/]+)-hierarchies\.html$" "/hierarchies/index.py?status=$1" [NC,PT,L]
RewriteRule "^/hierarchies/([^/]+)\.html$" "/hierarchies/index.py?see=$1" [NC,PT,L]
RewriteRule "^/hierarchies/([^/]+)/([^/]+)\.txt$" "/hierarchies/index.py?see=$2&only=$1" [NC,PT,L]
```

`index.py` is run through the `SetHandler` above rather than with
`WSGIScriptAlias`: combined with the `Alias`, a `WSGIScriptAlias` for
`index.py` is never reached, and Apache would serve the source of `index.py`
instead of running it.  The `data/` rule must come before the `.txt` one, or
`data/hierarchy-notes.txt` would be passed to `index.py`.  Check the
configuration and reload Apache (`apachectl` may be called `apache2ctl`,
or be replaced by `systemctl reload apache2` or `httpd`):

```sh
apachectl configtest && apachectl graceful
```

The site already works at this point, with the data from this repository.

### 5. Download the current data

As `SYNC_USER`, download the data from ftp.isc.org, including every monthly
log since May 2003 (about 280 files, a minute or two).  Do it once Apache
serves the site: the script also saves the `control.ctl`, `controlperm`,
`control.conf` and `PGPKEYS` files that the site generates.

```sh
su "$SYNC_USER" -c "$PYTHON -I $APP_DIR/scripts/sync_usenet_hierarchies.py --all-logs"
```

### 6. Refresh the data daily

Add a line like this one to `SYNC_USER`'s crontab (`crontab -e` as that
user), with your real paths: cron does not know the shell variables above,
and its `PATH` is minimal, so give the full path of `PYTHON`.

```
17 5 * * * cd /opt/usenet-hierarchies && /usr/bin/python3 -I /opt/usenet-hierarchies/scripts/sync_usenet_hierarchies.py
```

The script prints only on errors, and cron mails that output to
`SYNC_USER`.  To receive it, alias `SYNC_USER` to root or to yourself in your
mail system's aliases file (then run `newaliases`, or `postalias` with
Postfix).

### 7. Check the site

These pages should all load:

```sh
for p in "" fr.html checkgroups/fr.txt data/; do
    curl -s -o /dev/null -w "%{http_code} /hierarchies/$p\n" "$SITE/hierarchies/$p"
done
```


## Local hierarchies

ISC's files are the shared list of Usenet hierarchies, but a site may need
to list a hierarchy that ISC does not (a private one, for instance), to
correct an entry, or to carry on if ISC stops maintaining the list.  For
that, put files of your own in `DATA_DIR/local/`, in the same formats as the
files of ISC.  Each is optional:

| File | Format | Gives |
| ---- | ------ | ----- |
| `local/control.ctl` | entries of [`control.ctl`](https://ftp.isc.org/pub/usenet/CONFIG/control.ctl) | status, description, contact, URL, admin group, and the rules for control articles |
| `local/PGPKEYS` | entries of [`PGPKEYS`](https://ftp.isc.org/pub/pgpcontrol/PGPKEYS) | the PGP key that signs the control articles |
| `local/newsgroups` | lines of [`newsgroups`](https://ftp.isc.org/pub/usenet/CONFIG/newsgroups), in UTF-8 | the newsgroups and their descriptions |

An entry in a local file **replaces** the entry for the same hierarchy in
the matching ISC file; the other files of ISC still apply to it.  So a local
`control.ctl` entry for a hierarchy replaces its ISC `control.ctl` entry,
but its key still comes from ISC's `PGPKEYS` unless `local/PGPKEYS` has one
too.  The key's user ID appears in both files (in the `verify-` rules of
`control.ctl`), so give a new key in both.  Hierarchies that are in no ISC
file are added.

For example, a private hierarchy `bwh.*`:

```
## BWH (*PRIVATE* -- BlueWorldHosting private hierarchy)
# Contact: usenet@blueworldhosting.com
# URL: https://usenet.blueworldhosting.com/
# Admin group: bwh.admin
newgroup:usenet@blueworldhosting.com:bwh.*:doit
rmgroup:usenet@blueworldhosting.com:bwh.*:doit
```

with its newsgroups in `local/newsgroups`, a newsgroup per line, then a tab
(or spaces) and its description:

```
bwh.admin	Administration of the BWH hierarchy
bwh.general	General discussion
```

- **`control.ctl`.**  Each entry begins with `## NAME`, `## NAME (description)`
or `## NAME (*STATUS* -- description)`, where the status is one of those of
ISC: `PRIVATE`, `LOCAL`, `RESERVED`, `DEFUNCT` or `HISTORIC`.  Without a
status, the site shows the hierarchy as managed (or PGP-managed if it has a
key).  Lines before the first entry, and `## ` lines that are not in the
form of an entry's first line (such as a title), are comments, except a
heading with invalid spacing (see below).  A `## ` line
is an entry's first line when it holds one or more names separated by `,`
or `&`, with optional spaces around the separators. Names may
contain capital letters, digits, `-`, `+`, `_` and `.`. The first name must
start with a capital letter or digit. Put a space before an optional
description in parentheses. For example,
`## NOTE (read this first)` begins an entry for a hierarchy `NOTE`, whereas
`## Note: read this first` is a comment.
A heading with invalid spacing, such as a tab before the description,
ends the previous entry. Its settings are ignored until the next valid
heading, with a warning from the sync script.  A note is treated as a
heading with invalid spacing only if fixing its spacing would make it a
valid heading. For example, `##TODO` is a rejected heading because `## TODO`
is valid, while `##READ THIS FIRST` remains a comment because `READ THIS FIRST`
is not a valid hierarchy name or list of names.

- **`PGPKEYS`.**  Each entry begins with a line of underscores, then the name
of the hierarchy, `Key User ID:` and the key block, as in ISC's file.
A key block that is unfinished or holds bytes that are not UTF-8 is
ignored, with a warning from the sync script.  If the entry has no other,
complete key block, the hierarchy keeps the entry of ISC's `PGPKEYS`, if
any; otherwise the complete key replaces ISC's.

- **`newsgroups`.**  The local file lists *all* the newsgroups of each
hierarchy it mentions: they replace ISC's newsgroups of that hierarchy.
Blank lines and lines beginning with `#` are comments.

The files must be readable by `SYNC_USER`.  They are served with the rest of
`data/` (at `/hierarchies/data/local/`), so put nothing private in them;
the generated `control.ctl` and other files mention them.  The site picks
up changes at the next sync; to see them at once, run the sync as in step 5,
without `--all-logs`.

**If ISC is unreachable**, the sync keeps the copies it downloaded last,
still builds the site with the local files, then lists what it could not
download and exits with status 1 (so cron mails you).  **If ISC is gone for
good**, add `--no-isc` to the cron line: the sync then downloads nothing,
and the site is built from the last copies of ISC's files and the local
files.  A new site can also run from local files only, with `--no-isc` and
no ISC data at all.


## Support

To report an issue or ask a question, please use the [issue tracker on
GitHub](https://github.com/InterNetNews/usenet-hierarchies/issues).


## Source Repository

These projects are maintained using Git.  You can
access the current source on the [web interface of
GitHub](https://github.com/InterNetNews/usenet-hierarchies/) or by cloning the
repository at:

https://github.com/InterNetNews/usenet-hierarchies.git

When contributing modifications, either patches or Git pull requests are
welcome.


## License

The source code and manually maintained data of these projects are covered by
the following copyright statement and license:

> Copyright (c) 2007-2009, 2011, 2016, 2019, 2020, 2023-2024 Julien ÉLIE
>
> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the "Software"),
> to deal in the Software without restriction, including without limitation
> the rights to use, copy, modify, merge, publish, distribute, sublicense,
> and/or sell copies of the Software, and to permit persons to whom the
> Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in
> all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
> THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
> FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
> DEALINGS IN THE SOFTWARE.

This license does not apply to external data processed by these projects.
The list of newsgroups, PGP keys, the rules about the process of control
articles and the related logs come from https://ftp.isc.org/usenet/CONFIG/
and https://ftp.isc.org/pub/pgpcontrol/.  Those external data are
compatible with the above general license, and generated by the
[control-archive](https://github.com/rra/control-archive/) package.

The favicon used by the web site is under the flaticon license, requiring
the following attribution: [communication icons created by Vectors Market -
Flaticon](https://www.flaticon.com/free-icons/communication).

For any copyright range specified by files in this package as "YYYY-ZZZZ", the
range specifies every single year in that closed interval.
