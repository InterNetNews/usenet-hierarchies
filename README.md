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


## Requirements

To run the web site (see [`website/README.md`](website/README.md) for
details):

- Python 3 (tested with 3.9 and 3.13).

- Apache 2.4 with `mod_rewrite` and `mod_wsgi` built against the same
Python 3 (another WSGI server works too, but the URL rewriting below is
written for Apache).

- The Python module `unidecode`, used to generate the ASCII list of
newsgroups.

- Outgoing HTTPS access to ftp.isc.org, from which the data is downloaded
daily, and cron to schedule it.


## Quick Install Guide

These are the steps used for https://usenet.blueworldhosting.com/hierarchies/,
which runs in a SmartOS zone with pkgsrc (Apache 2.4 with the event MPM,
Python 3.13).  Adapt the package names and paths to your system; the paths
below are the defaults in the scripts.

1. Install `mod_wsgi` and `unidecode` for your Python 3:

    ```sh
    pkgin -y install py313-ap24-mod_wsgi py313-Unidecode   # SmartOS/pkgsrc
    apt install libapache2-mod-wsgi-py3 python3-unidecode   # Debian/Ubuntu
    ```

2. Create an unprivileged account for the daily download, so that neither
root nor the web server writes the data it fetches from the Internet.  On
illumos, cron refuses the jobs of a locked account, so give it "no password"
status instead (it still cannot log in with a password):

    ```sh
    groupadd hiersync
    useradd -g hiersync -c "usenet-hierarchies sync" -d /opt/usenet-hierarchies -s /bin/sh hiersync
    passwd -N hiersync
    ```

    On Linux, a system account works as is:
    `useradd --system --user-group -d /opt/usenet-hierarchies -s /bin/sh hiersync`.

3. Install the files.  Only the `data` directory is writable by `hiersync`;
`hierarchy-notes.txt` is maintained by hand in this repository, so copy it
again when it changes:

    | Files | Where | Owner |
    | ----- | ----- | ----- |
    | `website/index.py`, `style.css`, `favicon.ico` | `/usr/local/www/apache24/data/hierarchies/` | root |
    | `website/data/*` | `/usr/local/www/apache24/data/hierarchies/data/` | hiersync |
    | `website/lib/libusenet_hierarchies.py` | `/opt/usenet-hierarchies/lib/` | root |
    | `website/scripts/sync_usenet_hierarchies.py` | `/opt/usenet-hierarchies/scripts/` | root |

    For other paths or another site name, edit `_PATH` in
    `libusenet_hierarchies.py`, `_WEBSITE` and `_LIBUSENET` in `index.py`, and
    `URL_LOCAL` and `_LIBUSENET` in `sync_usenet_hierarchies.py`.  The sync
    script also reads the `USENET_HIERARCHIES_DATA`, `USENET_HIERARCHIES_LIB`
    and `USENET_HIERARCHIES_URL` environment variables (`mod_wsgi` does not
    pass `SetEnv` values to `os.environ`, so `index.py` uses the defaults).

4. Configure Apache.  The rules of `website/.htaccess` are needed in server
context when `AllowOverride` is `None`.  At the server level (adjust the
`LoadModule` path to where your package installed the module):

    ```apache
    LoadModule wsgi_module lib/python3.13/site-packages/mod_wsgi/server/mod_wsgi-py313.so
    WSGIRestrictEmbedded On
    WSGIDaemonProcess hierarchies user=www group=www processes=2 threads=4 display-name=%{GROUP} python-path=/opt/usenet-hierarchies/lib

    <Directory "/usr/local/www/apache24/data/hierarchies">
        Options FollowSymLinks
        AddDefaultCharset utf-8
        WSGIProcessGroup hierarchies
        WSGIApplicationGroup %{GLOBAL}
    </Directory>
    <Directory "/usr/local/www/apache24/data/hierarchies/data">
        Options Indexes
        AddCharset utf-8 .utf8
        IndexIgnore *.tmp
    </Directory>
    ```

    And in the `VirtualHost` serving the site:

    ```apache
    WSGIScriptAlias /hierarchies/index.py /usr/local/www/apache24/data/hierarchies/index.py
    RewriteEngine on
    RewriteRule "^/hierarchies$" "/hierarchies/" [R=permanent,L]
    RewriteRule "^/hierarchies/data/" - [L]
    RewriteRule "^/hierarchies/$" "/hierarchies/index.py" [PT,L]
    RewriteRule "^/hierarchies/([^/]+)-hierarchies\.html$" "/hierarchies/index.py?status=$1" [NC,PT,L]
    RewriteRule "^/hierarchies/([^/]+)\.html$" "/hierarchies/index.py?see=$1" [NC,PT,L]
    RewriteRule "^/hierarchies/([^/]+)/([^/]+)\.txt$" "/hierarchies/index.py?see=$2&only=$1" [NC,PT,L]
    ```

    Daemon mode keeps Python out of the Apache worker processes, and
    `mod_wsgi` reloads the application by itself when `index.py` changes.
    The `data/` rule must come before the `.txt` one, or
    `data/hierarchy-notes.txt` would be passed to `index.py`.  Then check the
    configuration and reload Apache:

    ```sh
    apachectl configtest && apachectl graceful
    ```

    The site already works at this point, with the data from this
    repository.

5. Download the current data from ftp.isc.org, including every monthly log
since May 2003 (about 280 files, a minute or two).  Run it once Apache serves
the site, as the script also saves the `control.ctl`, `controlperm`,
`control.conf` and `PGPKEYS` files generated by the site:

    ```sh
    su hiersync -c "/opt/local/bin/python3.13 -I /opt/usenet-hierarchies/scripts/sync_usenet_hierarchies.py --all-logs"
    ```

6. Refresh the data daily with `hiersync`'s crontab (the script prints
only on errors).  Give the full path to the Python that `unidecode` was
installed for, the same version as `mod_wsgi` (`/opt/local/bin/python3.13`
with pkgsrc, `/usr/bin/python3` on most Linux systems), as cron's `PATH` is
minimal:

    ```
    17 5 * * * cd /opt/usenet-hierarchies && /opt/local/bin/python3.13 -I /opt/usenet-hierarchies/scripts/sync_usenet_hierarchies.py
    ```

    Cron mails that output to `hiersync`; to receive it, alias `hiersync`
    to root or to yourself (with Postfix, add `hiersync: root` to the aliases
    file and run `postalias` on it).

7. Check that https://your.site/hierarchies/, `/hierarchies/fr.html`,
`/hierarchies/checkgroups/fr.txt` and `/hierarchies/data/` load.


## Support

To report an issue or ask a question, please use the [issue tracker on
GitHub](https://github.com/jrehmer/usenet-hierarchies/issues).


## Source Repository

These projects are maintained using Git.  You can
access the current source on the [web interface of
GitHub](https://github.com/jrehmer/usenet-hierarchies/) or by cloning the
repository at:

https://github.com/jrehmer/usenet-hierarchies.git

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
