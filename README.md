# Jokalala Scoop bucket

Scoop manifest for the [Jokalala](https://jokalala.com) static code security analyzer CLI
(Windows x64 and ARM64, no admin rights needed).

```powershell
scoop bucket add jokalala https://github.com/jkalala/scoop-bucket
scoop install jokalala-cli
jokalala --version
```

Upgrade with `scoop update jokalala-cli`.

Binaries come from the public [download mirror](https://github.com/jkalala/jokalala-releases/releases),
and Scoop checks each file against the SHA-256 recorded in the manifest. The manifest is updated by the
release pipeline.

`jkalala` is the project's GitHub namespace. Support: support@jokalala.com
