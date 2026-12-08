# AnyChat — what changed in 0.1.111

- Improved Windows archive setup reliability with shard lock waiting, complete shard diagnosis, and single-pass status reporting.
- Fixed update-hold recovery on Windows when Administrator or ACL permissions are involved.
- Added bounded retry for transient descriptor reads during archive access.
