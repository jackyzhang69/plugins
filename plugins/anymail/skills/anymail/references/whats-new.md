# AnyMail — what changed in 0.1.24

- Fixed local credential storage on Linux filesystems (such as btrfs, overlayfs, and FUSE) where directories report `st_nlink == 1`.

# AnyMail — what changed in 0.1.23

AnyMail now supports local account, draft, and credential storage on Linux x64 in addition to macOS Apple Silicon and Windows x64. Gmail and Outlook sign-in, mail search, drafts, and confirm-send now work across all three operating systems.

# AnyMail — what changed in 0.1.22

Nothing changes in how AnyMail works for you today. AnyMail is now ready for subscriptions, which are not switched on. If they are switched on later, mail commands will need an AnyForm or AnyCase subscription, and AnyMail will tell you and point you to https://jackyzhang.app/account/subscriptions. Signing in, health checks and sending feedback will keep working without one.
