+++
title = "HTTPS and certificates"
description = "The API and the web interface speak HTTPS on their own port, under a certificate each server makes for itself. How a client comes to trust it, and the three ways to replace it."
weight = 92
group = "Running it"
+++

A token on this API can change every zone the server answers for, and a directory sign-in
carries a person's password. Neither should cross a network in the clear, so the server
speaks TLS itself, on the port `api.listen` names, without a proxy and without a
certificate anybody had to bring.

## The certificate it starts with

On its first start a server makes a key and a self-signed certificate for it, and keeps
both in its database. It writes the key's fingerprint to its log at every start:

```console
level=INFO msg="API certificate" source=selfSigned fingerprint=sha256:52dcc01aa0bb75a2b526c8a340faac05dea8820132fdffd43ae4c825e484da7f expires=2029-02-23T16:44:49.000Z
```

The certificate names `localhost`, the host name, the loopback addresses, and the listen
address when that is a specific one. It is valid for 800 days. Apple's systems refuse a
server certificate valid for longer than 825 days, even one a person has chosen to trust,
so it stays under that. Two thirds of the way in, the server signs it again under the same
key and for the same names. The server checks this at start and every hour, so one that
was stopped past that point renews before it serves anything.

Because the key stays the same, a client that has pinned it, as `weg` does, never notices
the renewal. A browser does, because its exception is for the certificate rather
than the key, and it asks again about every eighteen months.

This certificate is what the server answers under until something replaces it, and what it
goes back to when that is removed.

## Plain HTTP, and from where

The port answers HTTPS and plain HTTP alike. The server looks at the first byte of each
connection: a TLS handshake gets the certificate, and plain HTTP is treated by where it
comes from.

- **From the machine itself**, over a loopback address, plain HTTP is served as it always
  was. `weg` on the server, a proxy on the same host and a Prometheus scraping
  `127.0.0.1` keep working without a change.
- **From anywhere else**, plain HTTP is answered with a redirect to the same address over
  HTTPS, and nothing else:

```console
$ curl -si http://192.0.2.53:8053/api/v1/zones
HTTP/1.1 308 Permanent Redirect
Location: https://192.0.2.53:8053/api/v1/zones
```

One request is the exception. `GET` or `HEAD` of `/api/v1/healthz` is served over plain
HTTP to anyone, because it needs no credential and says only whether the server is serving.
A load balancer that counted the redirect as healthy would otherwise call every server up.

A server left at the default `127.0.0.1:8053` is therefore reached exactly as before. Once
`api.listen` names an address other machines can reach, `weg serve` prints the API's address
with `https://`.

A port published from a container with `-p 127.0.0.1:8053:8053` looks local from the host,
but inside the container the connection does not arrive over loopback, so the server
redirects it. [Running Wegweiser](/docs/deployment/#container) has
what to type instead.

## How `weg` comes to trust it

An address given without a scheme is taken as HTTPS, unless it is a loopback one. A
certificate the system's roots vouch for is accepted as it is. One they do not, such as the
self-signed certificate, is shown to a person at a terminal by its fingerprint, once:

```console
$ weg zone list --server 192.0.2.53:8053
trust the certificate of https://192.0.2.53:8053, whose key has the fingerprint sha256:52dcc01aa0bb75a2b526c8a340faac05dea8820132fdffd43ae4c825e484da7f. Compare it with the one the server logged at start, or its Certificate page; trust it? [y/N] y
no zones. `weg zone create NAME` makes one, `weg zone import FILE` brings one in
```

Compare it with the log line above, or with the server's Certificate page, before answering.
A fingerprint checked only against the connection that offered it proves nothing. The answer
is kept in `~/.config/wegweiser/fingerprints.json`, beside the sessions, and the next run
asks nothing.

A program has no terminal to be asked on, so it names the fingerprint itself, with
`--fingerprint` or `$WEG_FINGERPRINT`. Without one it stops and says what to do:

```console
weg: https://192.0.2.53:8053 presents a certificate no root vouches for, with the key fingerprint sha256:52dcc01a…. Compare it with the one the server logged at start, or its Certificate page, and then pass it with --fingerprint or $WEG_FINGERPRINT
```

What is pinned is the public key, so a renewal under the same key keeps the pin. A key that
changes is refused, with both fingerprints named.

An `http://` address of another machine, such as a `$WEG_SERVER` exported long ago, is not
refused up front. The request goes out in the clear once, the server answers with its
redirect, and `weg` stops there rather than follow it:

```console
weg: the server at http://192.0.2.53:8053 answers HTTPS: use https://192.0.2.53:8053, or give the address without a scheme. This request already went out unencrypted, with any token it carried
```

`weg` follows a redirect only to the scheme, host and port it came from, because the token
or session would go along to wherever it pointed. A session that `weg login` kept under an
`http://` address is not found under the `https://` one, so a person signs in again once.

## In a browser

A browser warns about the self-signed certificate, and accepting it is an exception for that
site. Check the fingerprint the warning offers against the log before accepting. The
interface shows the same fingerprint on its [Certificate](/docs/web-interface/#certificate)
page once you are in.

The browser asks again after each renewal, about every eighteen months, and everybody who
uses the interface is asked. A certificate from a CA, through one of the three sources
below, ends the asking.

## Replacing it

Three sources replace the self-signed certificate, and one of them is in force at a time, so
an upload or a completed request also ends renewals through ACME. A replacement is served
from the next connection on, without a restart. A private key is never read back through
the API, and everything here needs the `admin` scope.

`weg certificate show` says which one is in force:

```console
$ weg certificate show
source       self-signed, made by the server itself
names        localhost, ns1.example.com, 127.0.0.1, ::1, 192.0.2.53
issuer       CN=wegweiser
valid        2026-12-16 to 2029-02-23
fingerprint  sha256:52dcc01aa0bb75a2b526c8a340faac05dea8820132fdffd43ae4c825e484da7f
```

### An upload

A chain and its key, both PEM, the certificate first and its intermediates after it:

```console
$ weg certificate upload --chain fullchain.pem --key privkey.pem
```

The key may be ECDSA P-256 or P-384, or RSA of at least 2048 bits. A chain that has expired,
or that belongs to another key, is refused. This suits a certificate that already exists,
for a name the server holds no zone for, or from a CA that is reached by hand.

### A request the server writes

When the key should never leave the server, the server makes it and writes a signing request
for the names it is given:

```console
$ weg certificate request ns1.example.com 192.0.2.53 --out ns1.csr
wrote a signing request for ns1.example.com, 192.0.2.53 to ns1.csr
```

The first name is the common name. A name may be a DNS name, a wildcard as its whole first
label, or an IP address. Nothing served changes yet. `weg certificate show` lists the
request as waiting until the chain the CA signs for it comes back:

```console
$ weg certificate complete --chain ns1.pem
```

A chain for another key is refused. One request waits at a time, and a new one replaces it.
`weg certificate cancel` forgets the request and its key.

### ACME

The server can order its certificate itself, from Let's Encrypt or from any ACME directory
named by its URL:

```console
$ weg certificate acme ns1.example.com --directory letsencrypt --email hostmaster@example.com
```

`letsencrypt-staging` is the directory to try it against first. A CA that wants an external
account binding hands out a key id and an HMAC key: the id goes to `--eab-key-id`, and the
key into a file that `--eab-key-file` names, so it stays out of the shell's history.

The order runs after the command returns, and `weg certificate show` says how the last
attempt went and when the next renewal is due. The server renews once a third of the
certificate's lifetime is left. An attempt that fails is tried again an hour later, and
gives up on itself after half an hour.

The challenge is DNS-01, answered from the server's own zones. The server writes the
challenge record as a commit like any other, so [history](/docs/history/) shows it arriving
and going, and takes it away once the order is settled.

- **Every name has to be in a zone this server holds.** For one that is not, the command
  refuses at once:

  ```console
  weg: no zone on this server holds ns1.example.com, so its ACME challenge cannot be answered from here
  ```

  A name the server holds no zone for gets its certificate through a request or an upload.
- **The CA has to be able to ask this server.** For Let's Encrypt that means a public
  delegation of the zone to it. A CA inside the network asks through its own resolver, which
  has to reach the server.

Each renewal is two commits to every zone its names are in, so the zone's serial moves twice
and its [secondaries](/docs/secondaries/) transfer it twice. Before the CA is sent to look,
the server waits up to two minutes for the zone's secondaries to hold the record, since the
CA may ask any of them, and logs it when they have not caught up. On a member of a cluster
that does not lead, the record is a write like any other and goes to the leader. While a
cluster has lost its majority, nothing is renewed through ACME. The third of the lifetime
left at renewal is the margin for that.

HTTP-01 and TLS-ALPN-01 are not offered. They need ports 80 and 443, which belong to
whatever else runs on the host.

### A CA with a private root

A CA run inside the network has a root that no system trusts by default, so both the server
and `weg` have to be told about it.

The server checks the ACME directory's certificate against its system's roots, so a private
CA's root goes into the bundle it reads. On Linux `$SSL_CERT_FILE` names a file that then
stands in for the system's bundle, for the whole process. In the systemd unit that is an
`Environment=` line in a drop-in, pointing at a file under `/etc`.

`weg` should then trust that root rather than a pin. An ACME order makes a new key every
time, so a fingerprint pinned on an ACME certificate breaks at its next renewal. Put the
root into the system's store on the machine running `weg`, or name it with `$SSL_CERT_FILE`
there too.

### Back to its own

```console
$ weg certificate reset
```

The server answers under its self-signed certificate again, the same one as before, so a
fingerprint pinned on it still holds. The certificate it replaces is gone, and a client that
trusted it through a CA no longer will. A request waiting for its chain keeps waiting.

### When it will not start on what it stored

A server whose stored certificate state cannot be read stops at its start rather than make
a new key, because a client that pinned the old one would find a key it never saw. The
error says what to do: start it once with `WEG_RESET_CERTIFICATE=1` in its environment, or
with `weg serve --reset-certificate` in a terminal. That puts a new self-signed certificate
in place of the stored state, and a waiting request and the ACME account go with it. Every
client that pinned the old key has to trust the new one, as after a first start.
`weg certificate reset` needs a running server, so it is no help here.

State the server can start with is left alone, so the variable does nothing once it has
worked. [Running Wegweiser](/docs/deployment/#joining-a-cluster-or-resetting-the-certificate)
shows the drop-in and the container's `-e`.

## In a cluster

Each member answers under its own name, so each has a certificate of its own. The key, the
certificate, a waiting request and the ACME account stay on the member and are never
replicated or exported. `weg certificate` describes the member it is sent to, and nothing is
forwarded to the leader. To see or change another member's, ask that member with `--server`.

A pin is kept per address, so `weg` asks once for every member it talks to.

## Watching it

`weg_api_certificate_expiry_timestamp_seconds` says when the certificate in force runs out,
whatever its source. An alert on it catches an uploaded certificate nobody renewed as well
as an ACME renewal that keeps failing. [Monitoring](/docs/monitoring/#metrics) has it with
the others.

## What is not built

Client certificates, OCSP stapling and HSTS are not offered. HSTS in particular would apply
to every port of the host, not just this one. Managing every member's certificate from one
member's page is not built either: the Certificate page describes the member the browser is
talking to. The reasoning is in
[D55](https://github.com/wegweiserzone/wegweiser/blob/main/docs/decisions/d55-the-api-speaks-tls.md)
and [D56](https://github.com/wegweiserzone/wegweiser/blob/main/docs/decisions/d56-the-self-signed-certificate-is-renewed.md).
