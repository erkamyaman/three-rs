# Security

three-rs decodes untrusted input: PNG, JPEG, WebP, KTX2, HDR and glTF (with
Draco and meshopt compression). A crash, hang or out-of-bounds read on a
crafted file is a security bug.

Use [private vulnerability reporting](https://github.com/erkamyaman/three-rs/security/advisories/new)
to contact the maintainers of this repository. Include the affected commit,
the input or a minimal reproducer, and the platform. Keep sensitive details
out of public issues.
