# pCloud Console Client

This is a simple Linux console client for pCloud cloud storage.

## Required libraries

- [Zlib](http://zlib.net/) — A Massively Spiffy Yet Delicately Unobtrusive Compression Library.
- [Boost](http://www.boost.org/) — Boost program options library used (header-only since Boost 1.69).
- [Pthread](http://www.gnu.org/)
- [Fuse](https://github.com/libfuse/libfuse) — Filesystem in Userspace.

Also requires the [CMake](https://cmake.org/) build system.

On Ubuntu you can run the following command:

```bash
sudo apt-get install cmake zlib1g-dev libboost-program-options-dev libpthread-stubs0-dev libfuse-dev libudev-dev
```

## Build steps

```bash
sudo apt-get install cmake zlib1g-dev libboost-program-options-dev libpthread-stubs0-dev libfuse-dev libudev-dev fuse build-essential git
mkdir console-client
git clone https://github.com/pcloudcom/console-client.git ./console-client/
cd ./console-client/pCloudCC/

cd lib/pclsync/
make clean
make fs
cd ../mbedtls/

cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 .    # flag required by CMake 4.0+
make clean
make
cd ../..

cmake -DCMAKE_POLICY_VERSION_MINIMUM=3.5 .
make
```

Note: the `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` flag is required with CMake 4.0+
(e.g. Ubuntu 25.04+); with CMake 3.28-3.31 (e.g. Ubuntu 24.04) a plain
`cmake .` only emits a deprecation warning, and with older versions it works
as before.

**Rebuilding after changes in `lib/pclsync`:** the top-level `make` does not
track changes inside `lib/pclsync` (it links the prebuilt `psynclib.a`), so
after editing any file there (e.g. `psettings.h`) run again:

```bash
(cd lib/pclsync && make clean && make fs)
make
```

## Installing

### Debian package (recommended)

From `pCloudCC/`, after `make`:

```bash
cpack -G DEB
sudo apt install ./pcloudcc_2.0.2_amd64.deb
```

This installs `/usr/bin/pcloudcc` and `/usr/lib/libpcloudcc_lib.so`, with
dependencies (libfuse2, libudev, ...) detected automatically. It replaces the
old upstream `pcloudcc 2.0.1-1` package. To bump the version, change
`CPACK_PACKAGE_VERSION` in `CMakeLists.txt`.

Avoid mixing it with `sudo make install`: that installs a second copy under
`/usr/local`, which comes first in `PATH` and hides the packaged one, and leaves
a root-owned `install_manifest.txt` that makes later `cpack` runs fail
(`rm -f install_manifest.txt` fixes it).

### Without installing

Since the binary is built with `RUNPATH=$ORIGIN`, `pcloudcc` and
`libpcloudcc_lib.so` may be copied together into any directory and run
from there (e.g. `/opt/pcloud`), or run straight from the build directory.

## Usage

Terminal command is `pcloudcc` and the `-h` option prints a short options description.

```
$ ./pcloudcc -h
pCloud console client v.2.0.1
Allowed options:
  -h [ --help ]             produce help message
  -u [ --username ] arg     pCloud account name
  -p [ --password ]         pCloud account password
  -c [ --crypto ] arg       Crypto password
  -y [ --passascrypto ] arg Use user password as crypto password also.
  -d [ --daemonize ]        Daemonize the process.
  -o [ --commands  ]        Parent stays alive and processes commands.
  -m [ --mountpoint ] arg   Mount point where drive to be mounted.
  -k [ --commands_only ]    Daemon already started pass only commands.
  -n [ --newuser ]          Switch if this is a new user to be registered.
  -s [ --savepassword ]     Save password in database.
```

Also there are several commands that the running service can execute. Commands are passed using:

```bash
pcloudcc -k
```

or by starting the daemon with `-o`.

Available commands are: `startcrypto <crypto pass>`, `stopcrypto`, `finalize`, `q`, `quit`

- `startcrypto <crypto pass>` — starts crypto using the given password.
- `stopcrypto` — stops the crypto.
- `finalize` — stops the running daemon.
- `quit`, `q` — exits the current client. Daemon stays alive.

Example usage scenario:

- Start the service manually:

  ```bash
  pcloudcc -u example@myemail.com -p -s
  ```

  Enter password and use the `-s` switch to save the password.

- Verify that the file system starts and mounts normally. If you don't have an existing user, use the `-n` switch to register a new user:

  ```bash
  pcloudcc -u example@myemail.com -p -s -n
  ```

  Notice that a new user may take a while to mount. Please be patient.

- Start the daemon service:

  ```bash
  pcloudcc -u example@myemail.com -d
  ```

- Verify the file system is mounted.

- At that point you can test passing some commands:

  ```bash
  pcloudcc -u example@myemail.com -k
  ```

  Or start the daemon with `-o`. Test unlocking and locking crypto if you have a subscription for it.

- Quit the client. Congratulations, your pCloud console client works properly. You can now add the `pcloudcc -u example@myemail.com -d` command to your startup scripts and thus mount the file system on startup.

**Notice that stopping the daemon will break pending background transfers!**

The current version of `pcloudcc` doesn't support a command to check whether there are pending transfers.
Locally cached files are located under the `~/.pcloud/Cache` directory. When there is only one file,
`~/.pcloud/Cache/cached` (usually large), this means transfers are complete.

## Running as a systemd user service

First log in interactively once, so the auth token is saved in `~/.pcloud/data.db`
(answer the 2FA prompt if the account has it; the device is marked trusted):

```bash
pcloudcc -u example@myemail.com -p -s
```

Wait for status `READY`, stop with Ctrl+C, then create
`~/.config/systemd/user/pcloudcc.service`:

```ini
[Unit]
Description=pCloud console client (FUSE mount)
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
# clear a stale FUSE mount left by a crashed instance ("Transport endpoint is not connected")
ExecStartPre=-/usr/bin/fusermount -uz %h/pCloudDrive
ExecStart=/usr/bin/pcloudcc -u example@myemail.com
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now pcloudcc.service
journalctl --user -u pcloudcc.service -f
```

The service has no terminal, so it cannot ask for a password or 2FA code. If
pCloud revokes the token (`BAD_LOGIN_TOKEN` in the journal), stop the service,
log in interactively again as above, and start it.

Note that `pcloudcc` renames its process, so in `ps`/`pgrep` it shows up as
`pCloudDrive`, not as `pcloudcc`.

## Troubleshooting

The library writes a debug log to `/tmp/psync_err.log`; the server error code
is in lines like `userinfo returned error 2000 Log in failed.`

- **`init failed`** — `~/.pcloud/data.db` is locked by another running
  instance (usually the systemd service; look for a `pCloudDrive` process).
  Stop it first: `systemctl --user stop pcloudcc.service`.
- **`Transport endpoint is not connected` on `~/pCloudDrive`**, and
  `fuse: missing mountpoint parameter` in the journal — a stale FUSE mount left
  by an instance that died without unmounting. The client reaches `READY` but
  cannot mount over it. Fix: `fusermount -uz ~/pCloudDrive`, then restart the
  service (the `ExecStartPre` line above does this automatically).
- **`BAD_LOGIN_DATA` with the right password** (error 2000) — wrong region.
  This fork defaults to the US servers (`binapi.pcloud.com`, location 1, see
  `PSYNC_API_HOST` and `PSYNC_LOCATIONID_DEFAULT` in `lib/pclsync/psettings.h`).
  Upstream switched the default to EU (`bineapi.pcloud.com`, location 2) in 2021,
  and the library falls back to this default whenever a token is rejected, so a
  US account gets stuck. For an EU account, set those back and rebuild
  (including `lib/pclsync`).
  You can check which region accepts your credentials with:

  ```bash
  read -rs PW; for h in api eapi; do echo "$h:"; curl -s "https://$h.pcloud.com/userinfo" \
    --data-urlencode "username=example@myemail.com" --data-urlencode "password=$PW" \
    --data "logout=1" | grep -E '"result"|"error"'; done; unset PW
  ```

  `2000` means wrong credentials or wrong region; `0` or a request for a code
  (`1022`) means the credentials are valid in that region.
- **Digest login** — pCloud no longer accepts `getdigest`/`passworddigest`
  logins (they fail with 2000), so the password is sent in plain text inside
  the TLS connection (`digest=0` in `lib/pclsync/pdiff.c`).
- **Stuck in `CONNECTING` → `OFFLINE`** — usually SSL pinning: the log shows
  `public key ... does not match any approved fingerprint`. pCloud rotated its
  certificate and the binary is too old; the pinned key hashes are in
  `lib/pclsync/psslcerts.h`. The old upstream 2.0.1 package (2018) has this problem.

## Older pre-built packages (no EU server support)

- Ubuntu 18.04 64 bit —
  [pcloudcc_2.1.0-1_amd64_ubuntu.18.04.deb](https://my.pcloud.com/publink/show?code=XZvLyi7Zsz7t1H0aYIFiawL4LSgN3uxLBUJX)
- Debian 9.9 64 bit —
  [pcloudcc_2.1.0-1_amd64_debian.9.9.deb](https://my.pcloud.com/publink/show?code=XZYVyi7ZseHyB89XXK0lVAdyy0AwQYl7osU7)
- Debian 9.9 32 bit —
  [pcloudcc_2.1.0-1_i386_debian.9.9.deb](https://my.pcloud.com/publink/show?code=XZuVyi7ZLevxTwQKGrSrxp8uIrQodBwDfX67)
