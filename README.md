# Something Engine Meta

Signed public revocation metadata for Something Engine.

`revoked.json` lists SHA-256 hashes of revoked license IDs. It contains no names and no plain IDs. The list is signed with
ECDSA P-256, and the installer and the Editor ignore a list whose signature is not valid.
