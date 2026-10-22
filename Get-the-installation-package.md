Krate installs from one **package** (also called a bundle): a compressed file that holds the cluster
files, the `krate` command, every Docker image the installation needs and the monitoring files. You
either download a ready-made package or build one on a machine that has internet access, and then
copy it to the server, which needs none. The [README](https://github.com/bso-d/Krate/blob/main/README.md) covers the whole flow.

## Pick the right package

| You want to run | Package name starts with | Docker packages included for |
| --- | --- | --- |
| Krate (four brokers) on Ubuntu | `krate-kraft-` | Ubuntu 24.04 (Ubuntu 22.04: see below) |
| EPC (two brokers) on RHEL 9 | `krate-epc-` | RHEL 9 |

Pick the processor type of the **server** as well: `amd64` for an x86_64 server, `arm64` for an ARM64
server.

Ready-made packages carry the Docker packages for Ubuntu 24.04 only. **For an Ubuntu 22.04 server,**
build the package yourself with `jammy` (Option B), or install Docker on the server yourself and skip
`./krate docker-install`.

## Option A: download a ready-made package

1. Open the [releases page](https://github.com/bso-d/Krate/releases).
2. Choose the newest release whose tag starts with `package-kraft-` (Krate) or `package-epc-` (EPC)
   and whose title starts with **Offline install package**. Releases titled **Broker images** are
   not what you need. The newest ready-made release may not match this guide yet: use the newest
   **Offline install package** release, and if its version is older than this guide, build the package
   yourself (Option B).
3. Download the `.tar.gz` for your processor type and the `.sha256` file that sits beside it. The
   release also lists an image-list file; keep it if you want a record of exactly which images the
   package holds.

## Option B: build the package yourself

Do this on a connected machine, not on the server.

**You need:** Docker Engine 25.0.3 or newer with Docker Compose, Bash, Git, Python 3, Node.js and
npm (for the Kafbat UI image; Node.js 22 is recommended), and GNU Make 4.0 or newer. On macOS install
GNU Make with `brew install make`; it is called `gmake`, and `./krate` finds it for you. The [README](https://github.com/bso-d/Krate/blob/main/README.md) lists these
requirements.

**Python needs a certificate store.** The build downloads files over HTTPS with Python. A Python
without a certificate store, for example the one from the python.org installer on macOS, stops at the
first download and prints:

> build.py: Python could not verify the HTTPS certificate of a download (unable to get local issuer certificate). If this Python has no certificate store (the python.org installer on macOS, until "Install Certificates.command" in /Applications/Python 3.x/ has run), run that once, or point SSL_CERT_FILE at the system CA bundle (macOS /etc/ssl/cert.pem, Debian/Ubuntu /etc/ssl/certs/ca-certificates.crt). Behind an HTTPS-inspecting proxy, use a copy of that bundle with the proxy's CA appended.

Fix it once, before you build. On macOS, run **Install Certificates.command** in the Python folder under
Applications. Or point the build at your system's certificate file; on macOS this command built the
package:

```bash
SSL_CERT_FILE=/etc/ssl/cert.pem ./krate package v1 arm64
```

Behind a proxy that inspects HTTPS, point `SSL_CERT_FILE` at a copy of that file with the proxy's
certificate authority appended.

1. Get the repository and go into the edition's directory.

   ```bash
   git clone https://github.com/bso-d/Krate.git
   cd Krate/kraft        # for EPC: cd Krate/epc
   ```

2. Build the package. `v1` is a label of your choice in the form `vN`; `amd64` or `arm64` is the
   server's processor type.

   ```bash
   ./krate package v1 amd64          # for an x86_64 server
   ./krate package v1 arm64          # for an ARM64 server
   ./krate package v1 amd64 none     # without Docker packages (the server already has Docker)
   ```

   The last word chooses the Docker installation packages to include: by default `noble` (Ubuntu
   24.04) for Krate and `rhel9` for EPC; `jammy` selects Ubuntu 22.04 and `none` leaves them
   out.

   The command builds the Kafbat UI image for the server's processor (this takes several minutes
   and needs internet access), downloads the Docker packages, saves every pinned image, checks the
   result and collects the source code that goes with the open-source components in the images (this
   also needs internet access). [LICENSE-SOURCES.md](https://github.com/bso-d/Krate/blob/main/LICENSE-SOURCES.md) explains that source code.

   **Plan about half an hour and 6 GB of free disk space on the build machine.** On one measured run
   with a fast connection, `./krate package v1 arm64` took about 25 minutes. The package came to
   1.54 GB and the source archive to 1.44 GB, and the build left about 5.5 GB under `dist/`: 2.8 GB in the
   release folder, 1.8 GB of download cache and 0.9 GB for the Kafbat UI build. Your figures will differ
   with your machine and connection.

3. Collect the result. For the first command above it is:

   ```text
   dist/release/package-kraft-v1/
   ├── krate-kraft-v1-amd64.tar.gz
   ├── krate-kraft-v1-amd64.tar.gz.sha256
   ├── krate-kraft-v1-amd64.tar.gz.images.lock.tsv
   ├── krate-kraft-v1-amd64.notes.md
   ├── krate-kraft-v1-amd64-sources.tar
   └── krate-kraft-v1-amd64-sources.tar.sha256
   ```

   The package, its checksum file and the image list are what you keep, together with the source
   archive (one file; only above 2 GiB is it split into `…-sources.tar.part…` pieces, which you join
   with `cat krate-kraft-v1-amd64-sources.tar.part* > krate-kraft-v1-amd64-sources.tar`). The image list
   records the exact images, their checksums and their processor type; a copy is also inside the
   package. [LICENSE-SOURCES.md](https://github.com/bso-d/Krate/blob/main/LICENSE-SOURCES.md) names the archive files and shows how to join and check a split
   archive.

   If the build stops because the source of a component could not be fetched, run it again with
   internet access. For a package that is only for your own use,
   `SOURCES_STRICT=0 ./krate package v1 amd64` lists the missing sources instead of stopping.

### The same build with `make`

`./krate package` runs these steps for you. If you prefer to run them one by one, the targets are
run **from the repository root** (the directory that holds the `Makefile`; from `Krate/kraft` that is
`cd ..`); `make help` lists every target and variable:

```bash
make kafbat-ui ARCH=amd64
make docker-debs UBUNTU_VERSION=noble ARCH=amd64
make docker-rpms RHEL_VERSION=9 ARCH=amd64
make bundle VERSION=v1 MODE=kraft ARCH=amd64 INCLUDE_DOCKER=1
make bundle VERSION=v1 MODE=epc ARCH=amd64 TARGET_OS=rhel9 INCLUDE_DOCKER=1
```

`kafbat-ui` builds the customised Kafbat UI image. `docker-debs` prepares the Docker packages for Ubuntu
(`UBUNTU_VERSION=jammy` also works) and `docker-rpms` those for RHEL. `bundle` then builds the package:
`MODE=kraft` for Krate, `MODE=epc` for EPC.

Build Krate and EPC packages separately when you include Docker packages, because they need
different operating-system packages. `NO_PULL=1` reuses images already on the build machine, which
must match the processor type. On macOS use `gmake` instead of `make`. `make bundle` writes the
package to `dist/krate-kraft-v1-amd64.tar.gz`, with its `.sha256` file and image list beside it.

## Check the package and copy it to the server

1. Copy the `.tar.gz` and its `.sha256` file to the server, for example with `scp` or removable
   media. The package is large, so allow time and disk space.

   ```bash
   scp krate-kraft-v1-amd64.tar.gz krate-kraft-v1-amd64.tar.gz.sha256 admin@krate.example.com:/tmp/
   ```

2. On the server, check the file against its checksum, in the directory that holds both files.

   ```bash
   sha256sum -c krate-kraft-v1-amd64.tar.gz.sha256
   ```

   The line it prints must end in `OK`. If it does not, the copy is damaged or incomplete: copy it
   again, and do not install it.

Next: [Install Krate](Install-Krate).

More detail: the [README](https://github.com/bso-d/Krate/blob/main/README.md) covers editions, downloads and installation; [LICENSE-SOURCES.md](https://github.com/bso-d/Krate/blob/main/LICENSE-SOURCES.md) covers the
source archive.
