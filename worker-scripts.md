# Usage
```yaml
- type: shell_script
  name: foobar
  script: /worker-script/foobar.sh
  interval: 3600
  another_options: values
```

# Scripts
## rsync.sh
- `path`: where downloaded files will be stored, e.g. `/mnt/abc`
- `source`: upstream, e.g.`rsync://foobar`
- `ignore_vanish`: When specified, ignore `file has vanished` error from upstream. Read more at https://unix.stackexchange.com/questions/86879/suppress-rsync-warning-some-files-vanished-before-they-could-be-transferred . By default this is not enabled. Example: `true`
- `exclude_hidden`: When specified, ignore all hidden files (i.e. starting with `.`). Used to fix broken partial files from upstream. By default this is not enabled. Example: `true`

## archlinux-cn.sh
Sync from Archlinux-CN.
- `path`: store path of packages
- `username`: username of `sync.repo.archlinuxcn.org`
- `password`: password of `sync.repo.archlinuxcn.org`

## awss3.sh
Sync from AWS S3 storage.
- `source`: S3 URL. e.g. `s3://static-rust-lang-org/rustup`
- `path`: store path of files

## bandersnatch.sh
Sync from PyPI.
- `path`: store path of packages
- `master`: upstream. e.g. `https://pypi.python.org/`