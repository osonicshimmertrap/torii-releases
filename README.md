<p align="center">
  <img src="images/icon.png" width="112" alt="Torii's icon: a gate">
</p>

<h1 align="center">Torii</h1>

<p align="center">
  A VPN client for your Mac's menu bar.<br>
  One click to connect, and only what you choose goes through the tunnel.
</p>

<p align="center">
  <a href="https://github.com/osonicshimmertrap/torii-releases/releases/latest"><b>Download Torii</b></a>
  <br>
  <sub>macOS 26 or later, Apple Silicon. For GlobalProtect gateways and OpenVPN servers.</sub>
</p>

<p align="center">
  <img src="images/torii-loop.gif" width="720" alt="Animation: Torii connects, and the chosen routes go through the VPN while everything else goes straight to the internet">
</p>

## Connect from the menu bar

Click the gate, press Connect, approve on your phone if your gateway asks
for it, or type a one-time code if your server wants one. The gate turns
green and the timer starts. Your password stays in the macOS Keychain.

<p align="center">
  <img src="images/anim-connect.gif" width="460" alt="Animation: the popover goes from Off to Signing in, asks for the approval on the phone, then turns green with the timer running and each route checked">
</p>

## Only what you choose goes through the VPN

A route is a name plus a host, an address or a network. Add the ones you
need, switch them on and off while connected, and everything else keeps
using your normal connection: video calls, music, downloads.

<p align="center">
  <img src="images/routes.png" width="760" alt="The Routes screen: your own routes, and a group of routes added from the server's suggestions">
</p>

Torii shows whether each route really works: amber while it is being
checked, green with the answer when the host responds through the tunnel,
red with the reason when it does not.

<p align="center">
  <img src="images/anim-route.gif" width="460" alt="Animation: a route is switched on, shows Checking in amber, then Routed in green">
</p>

## OpenVPN too

Add an OpenVPN profile from its `.ovpn` file, including the one inside a
Tunnelblick package. Torii shows the server, how it signs in
(certificate, key passphrase, username and password, one-time code) and
every setting it leaves out, with the reason. You approve the
configuration once with your Mac password, and the approved copy, private
key included, is readable only by the system. The profile shows where
each certificate and key came from, and when the certificates expire.

<p align="center">
  <img src="images/profiles-openvpn.png" width="760" alt="An OpenVPN profile: the server, how it signs in, and where each certificate and key came from, with expiry dates">
</p>

## Several connections at once

A GlobalProtect gateway for one job and an OpenVPN server for another,
both connected at the same time. The popover shows every connection at a
glance, as rings around one gate (Orbit) or as stacked cards (Passes);
choose in Settings. Click one to see its details. If two connections want
the same route, the first one keeps it, and you can move it.

<p align="center">
  <img src="images/anim-orbit.gif" width="420" align="top" alt="Animation: Orbit, two connections as rings around one gate; a click switches the details from Work to Office">
  &nbsp;&nbsp;
  <img src="images/popover-passes.png" width="420" align="top" alt="Passes: two connections as stacked cards, the one shown in front">
</p>

## Routes your server suggests

Some servers ask to send extra public addresses through the VPN, such as
the company's Jira. Torii never adds them behind your back. After you
connect, it lists them with their DNS name and the website they belong
to, where it can find them, and you tick the ones you want. Wide networks
start unticked, and a request to route everything is shown, not followed.
Not ready to decide? Press **Not now**, and Status keeps a link for
later.

<p align="center">
  <img src="images/server-routes.png" width="760" alt="The server suggests routes: each address with its DNS name, website and size, ticked or not">
</p>

## You always know what is going on

How long you have been connected, which address you got, how today's
sessions ended and why.

<p align="center">
  <img src="images/status.png" width="760" alt="The Status screen: two connections at the top, then connection details, a route summary and today's sessions with how each one ended">
</p>

When the network drops, Torii says so at once and does not pretend to be
connected. If the session survives, it carries on; if not, you are told
why and can connect again.

<p align="center">
  <img src="images/popover-lost.png" width="420" align="top" alt="Connection lost: an amber gate, a message, and a countdown">
  &nbsp;&nbsp;
  <img src="images/popover-off.png" width="420" align="top" alt="Off: your routes, ready for the next connect">
</p>

## A log you can read

Plain sentences first, the engine's own lines underneath for when you
need them. Each line names its profile. Filter it, copy it, export it.
Passwords and session cookies never reach it.

<p align="center">
  <img src="images/log.png" width="760" alt="The Log screen: plain-language lines named after their profile, with the engine's lines indented beneath them">
</p>

## Several servers, several profiles

Each profile has its own gateway or server, username and routes.
Duplicate one, export it without its password to hand to a colleague,
import theirs. An exported OpenVPN profile never carries the
configuration file or its keys.

<p align="center">
  <img src="images/profiles.png" width="760" alt="The Profiles screen">
</p>

## It leaves your Mac alone

- **Your normal connection stays the default.** The VPN never becomes
  your Mac's main network, and its name servers answer only for the
  server's own domains, or the ones you add.
- **A server cannot redirect the whole machine.** It may route private
  networks. Public addresses it asks for wait for your choice, and a
  request to route everything is not followed. Scripts in an OpenVPN
  configuration are never run.
- **It cleans up after itself**, also after a crash, and can remove
  itself completely, helper and saved passwords included.
- **Nothing else to install.** The VPN engines, OpenConnect and OpenVPN,
  are inside the app.

## It does not watch you

Torii talks to its author's server in exactly two cases:

- **Once per version:** that a copy was installed or updated, with the
  Torii version and the macOS version.
- **At most once a day, and when you ask:** "which version is the
  latest?", a question that carries nothing.

No identifier, no account. Never your gateway or server, username,
routes, host names or log. It counts copies, not people, and it tells you
all of this before it sends anything. Both can be switched off.

## Updates on a click

When a newer version exists, Torii tells you. It installs it only when
you press **Install update**, and only after checking the package against
a key built into the app, so only packages made by Torii's author are
accepted.

## Install

Torii is not signed with an Apple Developer ID, so macOS asks for an
extra approval the first time.

1. [Download](https://github.com/osonicshimmertrap/torii-releases/releases/latest)
   the disk image, open it, and drag **Torii** to **Applications** in
   Finder. Do not run it from the disk image or the Downloads folder.
2. Open Torii. macOS blocks it. Open **System Settings -> Privacy &
   Security**, scroll to the message about Torii, and press **Open
   Anyway**.
3. Add a profile. For GlobalProtect, click the gate in the menu bar and
   fill in a name, the gateway's host name, your username and your
   password. For OpenVPN, open Torii's window, go to **Profiles**, choose
   **Add OpenVPN** and pick your `.ovpn` file.
4. Press **Set up** and enter your Mac password. This installs Torii's
   helper and VPN engines.
5. Press **Connect**.

After an update macOS may ask once whether Torii may use the saved
password (choose **Always Allow**), and Torii may ask for your Mac
password to update its helper.

## Good to know

- GlobalProtect: username and password, with or without an approval on
  your phone. Certificate and SAML sign-in are not supported.
- OpenVPN: a `.ovpn` file. For a Tunnelblick package, pick the `.ovpn`
  inside it. Settings Torii does not take over, such as scripts and
  "route everything", are left out and listed when you import.
- Two OpenVPN servers that give out the same client network can't both
  use it. The second connection loses that network when the first
  disconnects, until it reconnects.
- A GlobalProtect gateway decides how long a session lasts, and some end
  the session when the tunnel is renewed at that limit. With **Keep the
  current tunnel** in Settings, Torii keeps the tunnel it has and the
  popover shows **Sticky**. On one gateway a session kept its tunnel for
  over 10 hours. Torii does not sign in again by itself.
- IPv4 only.
- Tested on one Mac, against one GlobalProtect gateway and one OpenVPN
  server.
- The screenshots show made-up names and addresses.

## Planned

- Fortinet gateways
- A "Shared" label for routes

## Licence

Torii is released under the [Functional Source License, Version 1.1, MIT
Future License](LICENSE.md). It bundles OpenConnect, GnuTLS and other
libraries under the GNU Lesser General Public License and similar
licences; OpenVPN under the GNU General Public License version 2, with
OpenSSL, LZ4 and LZO; and the Sparkle updater under the MIT licence.
Their licence texts are inside the app, and each release on this page
carries the exact source of both engines.

This repository holds the downloads and the list of versions that
installed copies read. It holds no source code.
