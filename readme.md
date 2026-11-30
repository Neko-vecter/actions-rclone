# actions-rclone

Downloads and installs the selected rclone release from GitHub as a Debian package. The action supports Linux AMD64 runners.

```yml
steps:
  - uses: actions/checkout@v7

  - uses: Neko-vecter/actions-rclone@main
    with:
      rclone-version: v1.76.0

  - name: Verify rclone
    run: rclone version
```
