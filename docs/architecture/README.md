# Architecture

The image is Alpine with wireguard-tools and one shell script, `entrypoint.sh`. The script checks the environment variables, writes a wg-quick config from them and brings the interface up. While the container runs, it logs when peers connect or drop, and it takes the tunnel down when the container stops. WireGuard itself runs in the host's kernel.

## Goals

- compwire runs a WireGuard server or client in a container, set up entirely through environment variables.
- A wrong setting stops the start with a message that names the variable.

## Non-goals

- Managing peers, such as a web interface, generated client configs or QR codes.
- Setting up the host, such as loading the kernel module or turning on IP forwarding.
- WireGuard outside the kernel, such as wireguard-go.

## Decisions

To reopen a decision, describe a concrete case where it causes a problem. Preferring another solution isn't enough.
