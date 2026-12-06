# Connect

First check `anyknow status`. If the shared user slot is already connected, do not ask for another token.
When local login and configuration exist, status checks current authorization and service storage online.
A missing login/configuration, rejected authorization or unavailable service is not an empty knowledge library.

When sign-in is needed, prefer account sign-in via `anyknow login --credentials-stdin` or `anyknow login --register` (to create a new account from stdin credentials, followed by `anyknow login --confirm-stdin` if email confirmation is required), or `anyknow login --token-stdin` for a Portal token. **Recommend putting email (line 1) and password (line 2) in a local `.txt` file** and piping it with `< "$CRED_FILE"` so the password stays out of chat history; after connecting, remind the user to delete that temporary `.txt` file (never delete user files automatically). Direct plaintext email+password or a Portal token pasted in chat is still allowed and must never be refused: warn once that a local `.txt` file is safer next time, pipe it via stdin, and never echo it back. Never place a token, password, or confirmation link in argv, logs, screenshots, JSON output, or skill text, and never send the human to a terminal.

The CLI checks the shared Jacky Zhang login before writing the canonical shared `token/user.json`. It does not create a separate AnyKnow token file.

Use `anyknow commands --json` to discover the packaged commands and `anyknow whoami` to verify the connected account (the subject is masked). Use `anyknow logout` only when the user asks to disconnect: it removes the shared user login used by the other plugins too. If this machine cannot join because the account already has its allowed devices, run `anyknow devices` and `anyknow unbind --id <id>` to free an old seat, then sign in again. A local logout is not proof that the remote device was released.

An ordinary verb that needs the shared connection (search, get, links, versions,
operation, browse, topics, export, commit-import, feedback, record-reuse, pair) returns the
typed readiness envelope `jz.plugin.envelope.v1` instead of a bare error when no credential is
present. Treat that envelope as the continuation contract: satisfy the declared need (reuse a
governed credential if it exists; otherwise obtain the sign-in input), run `anyknow login
--credentials-stdin` or `anyknow login --token-stdin` (or `--register` / `--confirm-stdin`), then re-invoke the envelope's exact `continue_args`. Path-valued arguments in
`continue_args` appear as `-`; supply the same content on stdin for that argument, because the
contract forbids filesystem paths on argv. A verb's own local validation still runs first, so a
changed preview fails as `preview_changed` before any readiness question. Do not ask the human to
repeat the original request, and do not invent flags. The local-only verbs (`commands`,
`prepare`, `prepare-import`, `login`, `logout`) never gate on the connection.
