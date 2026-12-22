# zukov

Port conflict diagnostic tool: zukov finds which process is holding a TCP or UDP port and explains how to release it.

## When you need it

A development server refuses to start because something is already listening, and the something is usually an earlier copy of the same server that outlived its terminal. The standard utilities can tell you, but their flags differ between Linux, macOS and the BSDs.

## Usage

```sh
zukov 3000
zukov --udp 5353
zukov --kill --grace 5 8080
```

Without `--kill` nothing is changed. With it, the process first receives SIGTERM and gets the grace period to exit before SIGKILL is sent.

## What you see

For each holder zukov prints the pid, the user, the full command line, the working directory and the age of the process. The directory is often the most useful of these: three identical `node server.js` entries become easy to tell apart when one of them lives in the project you deleted last week.

## Cases that look like bugs

- A socket in TIME_WAIT has no owner; it expires by itself, and setting SO_REUSEADDR lets a server bind anyway.
- A container runtime may hold the port through a proxy process, in which case stopping the container is the right fix.
- On recent macOS releases, port 5000 and 7000 are taken by the AirPlay receiver.
- A service manager will restart what you kill, and the unit name is printed so you can stop it properly.

## Permissions

Processes owned by another user appear with limited detail unless you run as root. zukov says when information was withheld rather than reporting the port as free, which is the mistake a bare `lsof` invites.

## Safety

It will not signal pid 1, its own parent shell or an ssh daemon, even with `--kill`. Killing by port is a blunt instrument, and these three are the ones people regret.

## Exit codes

A free port exits 0. An occupied port exits 1, or 0 if `--kill` released it, and a port that stayed occupied after SIGKILL exits 3.

## Finding a free port

Sometimes the holder is legitimate and you just need another number. `zukov --free 3000` prints the first unused port at or above the one given, checking both IPv4 and IPv6, so a start script can pick one without trial and error. Keep in mind that another program may claim it in the instant between the check and your bind; there is no way to reserve a port from outside.

## Listening address

Two processes can share a port number when they bind different addresses. A server on 127.0.0.1 and another on the IPv6 loopback will answer different clients, which explains the baffling case where a browser shows stale content although you restarted the server. The listing shows the bound address for every holder and marks such pairs.

## How it gathers data

On Linux it reads `/proc` directly and needs no external commands. On macOS it calls `lsof` with machine readable output.

## Watching

`zukov --wait 30 3000` blocks until the port becomes free or thirty seconds pass, which replaces the arbitrary sleep found in many restart scripts. It returns as soon as the socket is released.

## Installing

It is a single script with no third party dependencies and runs on any recent Python. A timeout exits with status 3.
