# Connect

First run `anymatch status`. If it shows the shared Jacky Zhang sign-in is already connected (from AnyMatch or any other Any plugin), do not ask the human again and do not say AnyMatch needs its own token: there is one sign-in for every Any plugin.

When sign-in is needed, you do it for the human; never tell them to open a terminal.

1. A local `.txt` file with the account email on line 1 and the password on line 2 is best. Pipe it straight in so the password never enters your context or the chat: `anymatch login --credentials-stdin < "$CRED_FILE"`. A file holding only a Portal token works with `anymatch login --token-stdin`. After a password sign-in succeeds, remind the human to delete the temporary `.txt` file; never delete their files yourself.
2. If the human pastes an email and password (or a token) into the chat, that is allowed but less safe: say once that a local `.txt` file is safer next time, still connect at once through stdin, never refuse and never repeat the value back.
3. No account yet: ask for the email and password they want (a `.txt` file is best) and run `anymatch login --register --credentials-stdin < "$CRED_FILE"`. Registration needs the human to open a link in an email: ask the human, in plain words, to click the link in their email, or to paste the link. If they paste it, send only the link with `anymatch login --confirm-stdin`. Then run `anymatch login --credentials-stdin < "$CRED_FILE"` to finish. If the email is already registered, `--register` signs in with the password given.
4. No file and no credentials yet: ask for a `.txt` file path (or the email and password, or an existing token). Do not ask them to run anything.

`login` takes exactly one of `--token-stdin`, `--credentials-stdin` or `--confirm-stdin`; `--register` is only added to `--credentials-stdin`. The four valid forms are `login --token-stdin`, `login --credentials-stdin`, `login --register --credentials-stdin` and `login --confirm-stdin`.

A secret never goes in an argument: the command refuses `--token`, `--password` and `--api-key` and does not echo the value. Use `anymatch whoami` to see who is connected (the account id is shortened). Use `anymatch logout` only when the human asks to disconnect; it removes the shared sign-in, so the other Any plugins lose it too.

## The typed "not connected" result

A product command that needs the connection and finds none does not fail. It prints a result with schema `jz.plugin.envelope.v1`, status `needs_agent`, and exits normally. Treat it as the continuation contract:

1. Connect as above, quietly, without narrating it.
2. Run the exact `continue_args` from the result. A path argument in them appears as `-`; give the same content on stdin.
3. Carry on with what the human originally asked. Do not ask them to repeat it and do not invent flags.

The commands that work without the connection are `commands`, `login`, `logout`, `status`, `doctor`, `schema`, `terms show` and a Tell Jacky preview (`feedback` without `--user-confirmed`). Every other command needs it, `feedback-list` and `feedback-status` included.

## After sign-in

Check `anymatch status` once. If it reports the account as not yet a verified member, follow the member-not-verified steps in the router. For a verified member whose `terms` show no `accepted_at`, follow the terms steps in the router. If the profile has no contact yet, follow the profile-incomplete steps. Then read the inbox once, as the router says.

If AnyMatch says it cannot check the account right now, that is the service being unavailable, not a wrong password: say so and try again once later.
