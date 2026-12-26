# @deckyard/github

A client for the [GitHub™](https://github.com/) REST API (version
`2022-11-28`) and its GraphQL™ endpoint, for github.com and GitHub Enterprise
Server. `call` reaches any REST endpoint, `getAll` follows the pages of a
list and `graphql` runs a GraphQL document. Typed verbs cover the daily
work: repositories, collaborators and webhooks; issues, comments, labels and
milestones; pull requests, reviews and merging; releases and their assets;
branches, tags and files; commits, commit statuses, check runs and Actions
(workflow runs, variables, secrets); gists with their files, revisions and
stars.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/github/" as github;

def c as github.Client init github.client("github.com");
$c = github.withToken($c, strings.trim(fs.readString("/run/secrets/github")));
io.printf("%s\n", github.currentUser($c).login);
```

A `Client` is a value. `withToken` and the other `with*` functions return a
changed copy, so assign the result back to `$c`.

A repository is named `owner/name`: `"BurntSushi/ripgrep"`. Times are the
RFC 3339 strings GitHub sends.

## Guides

| Page | What it covers |
|---|---|
| [Connecting](connecting.md) | the address, tokens, rate limits, any endpoint, GraphQL, timeouts and retries |
| [Issues and pull requests](issues.md) | issues, labels and milestones, pull requests, reviews |
| [Releases and files](releases.md) | releases, branches and tags, files |
| [Gists](gists.md) | creating, reading, revisions, forks and stars |
| [Commits and CI](ci.md) | reporting a check, commits, Actions |
| [Repositories](repositories.md) | finding and forking, settings, who may push, webhooks |
| [Errors](errors.md) | `GithubError` and the error kinds |

## Secrets

`setSecret` seals the value with the repository's public key (libsodium's
sealed box, through Jennifer's `crypto` library) before sending it, so
GitHub stores what only the Actions runners can open. `secrets` lists the
names; a value can never be read back.

## Requirements

Jennifer 0.29.0 or newer, the default `jennifer` binary, and the `net`
capability.

## Trademarks

GitHub™ is a trademark of GitHub, Inc. GraphQL™ is a trademark of LF
Projects, LLC. Other product and company names may be trademarks of their
respective owners. They are used only to identify the products this deck
works with. This deck is an independent project, not affiliated with,
sponsored or endorsed by GitHub, Inc.
