# Practical Punk: Companion Code

Companion code for the book **_Fast Perl Web Apps with Punk: A Practical Approach_**
(_Eight Real Applications, Built and Tested on WSL Ubuntu_) by David Grunwald.

Each zip holds one complete, tested web application built with
[Punk](https://metacpan.org/pod/Punk), a fast MVC web framework for Perl that compiles
the application once at startup and serves it from C through the
[Hyperman](https://metacpan.org/pod/Hyperman) server.

The main git repository for "Fast Perl Web Apps with Punk A Practical Approach"
https://github.com/dgrunwal/Every50YearsNothingChanges


## The applications

| Chapter | Zip | Application | What it teaches | Tests |
|---|---|---|---|---|
| 3 | `3_Greeter.zip` | Hello World and Greeter | The standard `punk new` layout: routes, captures, named routes, a controller, templates, a first test | 5 |
| 4 | `4_Todo.zip` | To-do list | Forms, Post/Redirect/Get, flash messages, sessions, CSRF, validation, a SQLite model | 62 |
| 5 | `5_Journal.zip` | Idea Journal | Markdown files as pages, search, an Atom/RSS feed, a sitemap, a terminal script | 49 |
| 6 | `6_Shorty.zip` | URL shortener | Models, redirects, click counting, rate limiting, caching, a JSON API | 81 |
| 7 | `7_Dashboard.zip` | Live dashboard | Server-Sent Events, timers, live `/proc` numbers, publish/subscribe across workers | 48 |
| 8 | `8_Members.zip` | Members-only site | Sign-up and sign-in, password hashing, roles, guards, an admin page | 134 |
| 9 | `9_Bookshelf.zip` | Bookshelf API | A spec-first JSON API from `openapi.json`: API keys, validation, cursor paging, docs | 137 |
| 10 | `10_DecisionLog.zip` | Decision Log | A tamper-proof record of who approved AI-generated code: audit trail, SHA-256 fingerprints, exports to SQLite and PostgreSQL | 223 |
| 11 | `11_PunkSearch.zip` | PunkSearch | Search uploaded Markdown and JSON five ways: uploads, wildcards, regular expressions, saved results | 104 |

Also in this repository:

- `sample_test_code/TinyGPT.py` - the sample file reviewed and fingerprinted in Chapter 10.
- `archives/` - earlier packagings of the same applications, kept for reference. Use the zips above.

## Requirements

Tested in November 2026 with:

- Windows with **WSL2** and **Ubuntu 24.04** (any recent Linux works the same way)
- **Perl 5.42**, installed with perlbrew
- **Punk 0.70** and **Hyperman 0.70**: `cpanm Punk`
- `sqlite3` for looking inside the databases: `sudo apt install sqlite3`
- PostgreSQL only for the optional Decision Log import (Chapter 10)

Chapter 2 of the book covers the full setup. Work in your Linux home folder (`~`), not under `/mnt/c`.

## Quick start

Each zip unpacks to one folder named with its chapter number. The book's commands use
the plain name (`~/Todo`), so rename the folder after unzipping:

```bash
cd ~
unzip /mnt/c/Users/<you>/Downloads/4_Todo.zip     # creates ~/04_Todo
mv 04_Todo Todo
cd ~/Todo
cat README.md                                     # setup steps for this application
```

`<you>` is your Windows user folder. Run `ls /mnt/c/Users` to see its exact name.

Then, for any application:

```bash
echo "export TODO_SESSION_KEY=$(punk secret)" >> ~/.bashrc    # once; each app names its own key
source ~/.bashrc
prove -l t                                                    # run the tests
plackup -s Hyperman --port 8080 --workers 4 app.psgi          # start it
```

Open http://localhost:8080 and stop the server with **Ctrl+C**. Applications with a
database also need `perl bin/setup-db.pl` once. **Each application's own `README.md` has
its exact steps**: the key name, database setup, logins and test commands. Follow that
README first.

## Good to know

- **One application at a time on port 8080.** Stop the previous one first (`fuser -k 8080/tcp`) or use `--port 8081`.
- **Page looks unstyled after switching apps?** Every app serves `/static/style.css`, so the browser may show a cached copy. Reload with **Ctrl+Shift+R**.
- **"localhost refused to connect"?** Try http://127.0.0.1:8080, or run `wsl --shutdown` in PowerShell and start again.
- **Copying files from Windows** can add hidden `:Zone.Identifier` files. Remove them with `find ~ -name "*:Zone.Identifier" -delete`.
- **Keys and tokens live in `~/.bashrc`**, never in the code. If a command adds a second line for the same key, the last one wins. Each README shows how to fix that.

## About Punk

Punk, Hyperman and Fetch are written by Robert Acock (CPAN author
[LNATION](https://metacpan.org/author/LNATION)). Source code is at
https://github.com/ThisUsedToBeAnEmail/Punk. This repository holds only the book's
example applications.

## License

© 2026 David Grunwald. The example code is provided for readers of the book to
learn from and adapt.
