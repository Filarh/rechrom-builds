# rechrom-builds

Daily unofficial Linux builds of [rechrom/rechrom](https://github.com/rechrom/rechrom),
optimized for Haswell (`-C target-cpu=haswell`). Only builds when upstream `main` changes.

```bash
gh release download -R Filarh/rechrom-builds -p '*.tar.gz' -O - | tar -xz -C ~/.local/opt
```
