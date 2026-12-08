# hello-koba

A small Python script packaged as a .deb for Ubuntu, built by hand with dpkg-deb, without packaging helpers like debhelper. I made it to learn how Debian packaging works: the package layout, the control file, the required docs, and linting with lintian.

## Package layout

```
hello-koba_1.0_all
├── DEBIAN
│   └── control
└── usr
    ├── bin
    │   └── hello-koba
    └── share
        └── doc
            └── hello-koba
                ├── changelog.gz
                └── copyright
```

## Build

```bash
dpkg-deb --root-owner-group --build hello-koba_1.0_all
```


## Test

Start an Ubuntu container

```bash
docker run --rm -it -v "$PWD":/work -w /work ubuntu:24.04 bash
```

Install and run

```bash
apt-get update
apt-get install -y ./hello-koba_1.0_all.deb
hello-koba
```

Lint

```bash
apt-get install -y lintian
lintian hello-koba_1.0_all.deb
```

Expected Output

```
Hello from my first .deb package!
```

## What I learned

- Package managers install into /usr/bin. /usr/local is reserved for software the admin installs by hand, so a package putting files there could collide with them.
- Depends: python3 is a requirement so that when someone installs the package, it checks for python 3 and installs it if missing.
- --root-owner-group makes sure the package is owned by root, not by the build machine’s user ID, which won’t exist on other systems.
- Lintian flagged /usr/local as the wrong install location, plus a missing copyright file and changelog. I moved the script to /usr/bin and added both docs.
