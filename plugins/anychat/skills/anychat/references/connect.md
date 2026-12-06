# Connect AnyChat

## Product contract

- One free Portal login works across every official plugin. If AnyChat is
  already connected, continue without asking again.
- The host agent performs connection for the human. The human never opens a
  terminal, runs a command, finds a credential file, or repeats a credential
  already available to the host.
- AnyChat owns credential validation and storage. Do not explain its private
  authentication flow, storage layout, endpoints, or token transformation.

## Host-agent flow

1. Run `"$ANYCHAT_BIN" whoami --json`. If connected and entitled, silently
   continue the original request.
2. Otherwise first reuse a governed shared credential already available to the
   host agent. If none is available, recommend that the user put their Portal
   email on line 1 and password on line 2 of a local `.txt` file (and pass it
   via `< "$CRED_FILE"`) so the password stays out of chat history, or provide a
   readable local file containing the Portal token, or register a new free
   account. Direct plaintext email+password or a pasted token in chat is also
   allowed and never refused: warn once that a local `.txt` file is safer next
   time, pipe it via stdin, never echo it back, and continue immediately. Do
   not ask the human to run anything, search for a path, or repeat a credential
   the host can already access.
3. Read the value through the agent tool channel and pipe it to one of:

```bash
"$ANYCHAT_BIN" login --credentials-stdin --accept-personal-use < "$CRED_FILE"
"$ANYCHAT_BIN" login --register --accept-personal-use < "$CRED_FILE"
"$ANYCHAT_BIN" login --token-stdin --accept-personal-use
```

   For `--credentials-stdin` or `--register`, pass email and password on stdin
   (two lines or JSON). If the user used a temporary `.txt` credential file,
   remind them to delete that `.txt` file after connecting (never delete user
   files automatically). If registration asks for email confirmation, ask the
   user for the confirmation link or verification code, pipe it to:

```bash
"$ANYCHAT_BIN" login --confirm-stdin
```

   and then re-run `"$ANYCHAT_BIN" login --credentials-stdin --accept-personal-use`.

4. Secrets go over stdin only. Never put them on argv, repeat them in chat,
   print them, log them, screenshot them, or include them in feedback.
5. Confirm connection using masked product output, then resume the user's
   original request. Do not require the human to ask for setup separately.

If the human pasted plaintext email+password or a token directly into chat,
warn once that a local `.txt` file is safer next time, pipe via stdin without
echoing it back, and continue immediately. Never refuse a valid current request
just because the safer delivery method was not used.

## Updating

A newer version shows up as a one-line notice (see **Updates** in the router).
It never blocks the request. Update only after the human agrees: refresh through
the host and run `doctor --repair-install` from the new package, as the router
describes. When the host cannot refresh the plugin, `"$ANYCHAT_BIN" update --json`
installs the official package; switch to its validated `active_bin` and read its
returned `active_skill` completely. Never refresh or clone a Git marketplace for
an AnyChat-only update.

## Talk to the human

Use only: “需要先登录一次免费账号” or “登录成功，我继续处理刚才的事情。”
Do not describe credentials, endpoints, local files, internal errors, or CLI
mechanics unless one plain product support code is necessary for the next safe
action.
