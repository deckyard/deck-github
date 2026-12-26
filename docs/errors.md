# Errors

Every failure is a `github.GithubError` (kind `"github"`). The message names
the request, the HTTP status and GitHub's reason, and the status is the
`status` field, so a handler branches on it rather than on the text:

```text
github: GET /repos/me/missing: HTTP 404: Not Found
github: POST /repos/me/app/labels: HTTP 422: Validation Failed (name already_exists)
github: GET /user/repos: HTTP 403: API rate limit exceeded [rate limit exhausted; resets at 2026-11-14T18:00:00Z]
```

```jennifer
try {
    def r as github.Repository init github.repository($c, "me/missing");
} catch (e) {
    if ($e.kind == "github" and $e.status == 404) {
        io.printf("no such repository, or the token may not see it\n");
    } else {
        throw $e;
    }
}
```

A list past `MAX_PAGES` pages, a reply over its size cap, or a reply past
the JSON decoder's nesting or node caps, is kind `"limit"` instead, a deadline is kind `"timeout"`, and a connection closed
under a request is kind `"closed"` (each a plain `Error`). A network
failure (refused, reset, unreachable, DNS, TLS) is the `net.NetError` the
interpreter raised, kind `"net"`, passed on unchanged: its `reason` says
what failed, and `sent` false means GitHub never got the request, so it is
safe to repeat. A helper that takes a caught error of the deck is typed
`github.GithubError`, not `Error`.
