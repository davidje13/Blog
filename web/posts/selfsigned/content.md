---
title: 'Trusting Self-Signed HTTPS Certificates'
author: David Evans
created: 2026-12-09
tags:
  - security
---

# Trusting Self-Signed HTTPS Certificates

Generating self-signed certificates is often needed for testing, as well as
running private services on a local network. OpenSSL makes it easy to generate
keys and certificates, but to have a browser trust those certificates requires
[jumping through a few hoops](https://dictionary.cambridge.org/dictionary/english/jump-through-hoops).
This post shows a simple, secure, fully scriptable way to generate a self-signed
root Certificate Authority which Firefox, Chrome, macOS, and others will accept,
and how to use it to create self-signed certificates for HTTPS (including
multi-domain and wildcard certificates).

## Generating the root CA

First we need to create our own Certificate Authority for the clients to trust.
This is necessary even if we only want to issue a single certificate, but once
we have it installed in the clients, we'll be able to use it to generate as many
certificates as we like with no further setup.

```sh
cat >root.conf <<EOF
[req]
distinguished_name=dn
prompt=no

[dn]
CN="My Self Signed Certificate"

[ex]
basicConstraints=critical,CA:TRUE,pathlen:0
nameConstraints=critical,@names

[names]
# customise this with the domains you want
# to be allowed to issue certificates for
permitted;DNS.1=example.com
permitted;DNS.2=.example.com
permitted;DNS.3=.local
# (etc.)
EOF

openssl req -x509 \
  -config root.conf -extensions ex \
  -newkey rsa:3072 \
  -days 1 \
  -nodes -keyout root.key -out root.crt;

chmod 0600 root.key;
```

This generates a private key `root.key` and public certificate `root.crt` which
will be valid for 1 day, and is permitted to issue certificates for the
`example.com` domain, its subdomains, and all `.local` domains (the domain
restriction is optional, but highly recommended for security if the key is
compromised).

If you're debugging or curious, you can inspect the generated certificate with:

```sh
openssl x509 -noout -text -in root.crt;
```

### Breakdown

- [`openssl req`] with `-x509` generates a certificate;
- `-config root.conf` loads options from the `[req]` section of `root.conf`,
  which we wrote above:
  - `[req]` begins the "request" section of the config;
  - `distinguished_name=dn` specifies that we are using the `[dn]` section below
    to configure the "Distinguished Name" part of the certificate (this is the
    only mandatory information);
  - `prompt=no` blocks interactive input requests (anything unspecified is
    assumed to be skipped);
  - `[dn]` begins a section arbitrarily named `dn`, referenced by the
    `distinguished_name` configuration above[^section-name];
  - `CN="My Self Signed Certificate"` sets the Common Name for this certificate,
    which is displayed to the user in some places. It can be anything, but you
    should pick a name which you will be able to recognise later on for
    management.
- `-extensions ex` adds the certificate extensions listed in the `[ex]` section
  of `site.conf` (as with `dn`, `ex` is an arbitrary name here);
  - `basicConstraints=critical,CA:TRUE,pathlen:0` marks the certificate as a
    Certificate Authority, and specifies that it may not be used to sign
    subordinate CA certificates (i.e. valid chains may only contain this
    certificate + the site certificate, no intermediaries);
  - `nameConstraints=critical,@names` is an optional extension which restricts
    the domains which this CA can issue certificates for (setting this is not
    required, but is recommended as a way of limiting exposure if the private
    key is compromised);
  - `[names]` begins a section arbitrarily named `names`, referenced by the
    `nameConstraints` configuration above. It contains a series of entries in
    the form `permitted;DNS.*=<domain>`, with each having a unique
    number[^numbering].
- `-newkey rsa:3072` specifies that the
  [RSA algorithm](https://en.wikipedia.org/wiki/RSA_cryptosystem) should be used
  for signing the certificate, with a newly generated random 3072-bit
  key[^key-length];
- `-days 1` sets how long until the certificate expires, here set to 1 day for a
  simple short-term test certificate, but it can be increased[^days-limit];
- `-nodes` disables encryption of the private key[^des];
- `-keyout root.key` sets the filename to use for the generated root private
  key;
- `-out root.crt` sets the filename to use for the generated root public
  certificate.

Finally, `chmod 0600 root.key` ensures that the private key is only readable by
the current user (as a security measure). It's also fine (but not necessary) to
delete `root.conf` at this point.

## Installing the root CA certificate

We now have a valid root certificate which can be added to a browser or
operating system. Note that _only_ `root.crt` should be distributed / installed;
the `root.key` file must be kept secure and secret. This is because anybody with
the key can issue certificates for any domain matching the `nameConstraints`
entries, and these will be trusted by all clients which have installed
`root.crt`.

### Adding to Firefox

1. Open `about:preferences#connectionSecurity` (at time of writing, this is
   accessed in "Settings" &rarr; "Privacy and security" &rarr; "Advanced
   settings");
2. Click "Manage Certificates";
3. In the "Authorities" tab, click "Import...";
4. Select the `root.crt` file created earlier;
5. Tick the "Trust this CA to identify web sites" box and click OK.

The certificate can be removed when you no longer need it by selecting it in the
list and clicking "Delete or distrust...".

### Adding to Chrome

1. Open `chrome://certificate-manager/localcerts/usercerts` (at time of writing,
   this is accessed in "Settings" &rarr; "Privacy and security" &rarr;
   "Security" &rarr; "Manage certificates" &rarr; "Installed by you")
2. In the "Trusted certificates" section click "Import";
3. Select the `root.crt` file created earlier.

The certificate can be removed when you no longer need it by finding it in the
list and clicking the bin icon.

### Adding to macOS

This is a relatively dangerous way to trust a certificate, since it will be
trusted by all applications. However it is sometimes necessary to install a
certificate at this low-level, and this is the only way to trust the certificate
in Safari. When installing a certificate at the OS level it is important to use
`nameConstraints` (as shown above) to avoid a situation where a compromised
`root.key` makes the entire system vulnerable.

1. Open the app: "Keychain Access"
   - if it suggests opening "Passwords" instead, ignore this and continue to
     open Keychain Access; the Passwords app does not manage Certificates.
2. Click the menu option "File" &rarr; "Import Items..." and select the
   `root.crt` file created earlier (alternatively, drag `root.crt` into the
   window);
3. Find the imported certificate in "login" &rarr; "Certificates", right-click
   it, and select "Get Info";
4. In the Info dialog which appears, expand the "Trust" section and change the
   selection for "Secure Socket Layer (SSL)" to "Always Trust";
5. Close the Info dialog and enter your password when prompted.

Note that macOS / Safari enforce lifespan limits on self-signed certificates. If
your certificate is valid for too long (more than 825 days), it will be
rejected.

The certificate can be removed when you no longer need it by finding it in the
list and pressing backspace, then entering your password when prompted.

## Generating a HTTPS certificate

On its own, the root certificate is not very useful. Let's generate a HTTPS
certificate from it (in this example, we create a certificate for
`example.com`):

```sh
cat >site.conf <<EOF
[req]
distinguished_name=dn
prompt=no

[dn]
CN=example.com

[ex]
keyUsage=digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=DNS:example.com
EOF

openssl req \
  -config site.conf -extensions ex \
  -newkey rsa:3072 \
  -nodes -keyout site.key -out site.csr;

chmod 0600 site.key;

openssl x509 -req \
  -in site.csr \
  -CA root.crt -CAkey root.key \
  -CAcreateserial \
  -copy_extensions copy \
  -days 1 \
  -out site.crt;
```

Note: macOS' bundled LibreSSL does not support `-copy_extensions` and will show
the error:

> ```
> unknown option -copy_extensions
> ```

If you encounter this, you will need to use this slightly altered form of the
second `openssl` command (which works everywhere but is not as close to a real
certificate request flow):

```sh
openssl x509 -req \
  -in site.csr \
  -CA root.crt -CAkey root.key \
  -CAcreateserial \
  -extfile site.conf -extensions ex \
  -days 1 \
  -out site.crt;
```

### Breakdown

This time we had to begin by creating a Certificate Signing Request (CSR) file,
then pass that through to a second stage to generate the certificate itself. In
OpenSSL's imagination, the site owner performed the first step, and sent the
resulting CSR to the CA, who then performed the second step and sent the final
certificate back. This is how the process works for non-self-signed
certificates.

The first `openssl` call mimics the process a site owner would follow to create
a Certificate Signing Request:

- [`openssl req`] without `-x509` generates a CSR;
- `-config site.conf` loads options from the file `site.conf`. The `[req]` and
  `[dn]` sections are the same as we used for our root CA, but this time the
  `CN` option specifies which domain the certificate is for;
- `-extensions ex` adds the certificate extensions listed in the `[ex]` section
  of `site.conf` (as before, `ex` is an arbitrary name here);
  - `keyUsage=digitalSignature` enables the use of the certificate key for
    signing data, which is needed by the HTTPS protocol;
  - `extendedKeyUsage=serverAuth` specifies a more specific usage for the
    certificate key: server authentication (other possible values include
    `clientAuth` which would be used in
    [mTLS](https://www.cloudflare.com/learning/access-management/what-is-mutual-tls/),
    for example);
  - `subjectAltName=DNS:example.com` specifies our domain a second time as a
    "Subject Alternative Name" (this duplication is required because many
    clients do not trust the "Common Name", but "Common Name" is a mandatory
    field);
- `-newkey rsa:3072` again specifies that we use the RSA algorithm with a new
  randomly generated 3072-bit key (note that this is a new key, not the same one
  that was used for the root CA);
- `-nodes` again disables encryption of the generated key;
- `-keyout site.key` sets the filename to use for the generated private key for
  the site;
- `-out site.csr` sets the filename to use for the generated Certificate Signing
  Request.

And `chmod 0600 site.key` again ensures that the private key is only readable by
the current user as a security measure.

For debugging you can inspect the generated CSR file with:

```sh
openssl req -noout -text -in site.csr;
```

The second `openssl` call mimics the process a CA would follow to issue a
certificate from a request:

- [`openssl x509`] with `-req` specifies that we want to exchange a CSR file for
  a signed certificate;
- `-in site.csr` specifies our input CSR file, generated in the previous step;
- `-CA root.crt -CAkey root.key` specifies the certificate authority files to
  use to sign the request (i.e. the root certificate which will be chained to
  the new site certificate);
- `-CAcreateserial` enables automatic creation of a `.srl` file (if it does not
  already exist) to track serial numbers used in issued certificates, which
  should be unique;
- `-copy_extensions copy` allows copying all extension fields from the CSR into
  the issued certificate (in a real CA this would be an insecure operation
  unless the requested extensions are checked first, but here we own the
  creation of the CSR anyway, so we can trust it blindly);
  - the alternative `-extfile site.conf -extensions ex` grabs the same extension
    information directly from the original `site.conf`, instead of getting it
    from the CSR. The result is the same, but in the real world the data always
    comes from the CSR.
- `-days 1` again sets how long until the certificate expires (it can be set to
  any value, but setting it beyond the expiry of the root certificate itself is
  pointless since clients will reject the entire chain if any certificate has
  expired);
- `-out site.crt` sets the filename to use for the generated public certificate
  for the site.

At this point, `site.conf` and `site.csr` can be safely deleted if you want.

As with the root certificate, to inspect the generated certificate for debugging
simply run:

```sh
openssl x509 -noout -text -in site.crt;
```

## Using the certificate

We now have a private key and public certificate for our chosen domain, which we
can provide to our web server of choice. For example, in
[NGINX](https://nginx.org/) we would write:

```nginxconf
server {
  server_name example.com;
  listen 443 ssl;
  listen [::]:443 ssl;

  ssl_certificate /path/to/site.crt;
  ssl_certificate_key /path/to/site.key;

  # (rest of site config here)
}
```

Note that we do not need to tell it about the `root.crt` or `root.key` files;
the server has no use for them. `root.key` is only used when issuing new
certificates, and `root.crt` is known to the clients and identified by the
"Issuer" in `site.crt`.

## Generating a multi-domain HTTPS certificate

We can make as many separate certificates as we like by repeating the
[Generating a HTTPS certificate](#generating-a-https-certificate) steps above,
but if we want a single certificate to cover more than one domain, we need to
specify more than one "Subject Alternative Name":

```sh
cat >site.conf <<EOF
[req]
distinguished_name=dn
prompt=no

[dn]
CN=example.com

[ex]
keyUsage=digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=@alternate_names

[alternate_names]
DNS.1=example.com
DNS.2=foo.example.com
DNS.3=bar.example.com
DNS.4=other.local
EOF

# the rest of the request is the same as for a single domain above
```

The only part which has changed here is that `subjectAltName`'s value now begins
with an `@`, which shows that it references another section (`alternate_names`
in this example) containing multiple values for the field.

Within `alternate_names`, each domain is listed on its own line, with a unique
number, similar to the format used by `nameConstraints` above (and again this
number is not part of the certificate; it is only needed due to the way
OpenSSL's configuration format works).

We must still duplicate one of the entries as the `CN` value. Which of them we
choose does not matter, but it must be included in the alternate names list.
Most sites use their root domain for the `CN` value.

### Generating a wildcard HTTPS certificate

We're allowed to have a single wildcard domain in a certificate. If we want to
use one, it must be listed as the `CN`:

```conf
[req]
distinguished_name=dn
prompt=no

[dn]
CN=*.example.com

[ex]
keyUsage=digitalSignature
extendedKeyUsage=serverAuth
subjectAltName=@alternate_names

[alternate_names]
DNS.1=*.example.com
DNS.2=example.com
DNS.3=foo.bar.example.com
```

Note that `*` wildcards always match exactly one component of the URL, so in the
example above we still need to add explicit entries for `example.com` (without
any subdomain) and `foo.bar.example.com` (with 2 subdomains).

## Troubleshooting

If you're having trouble importing certificates into your browser / operating
system, or you managed to import them but sites are still shown as untrusted,
there are a few things to check:

Run `openssl x509 -noout -text -in site.crt` to inspect the actual contents of
your generated certificate:

- Does the certificate expire too far into the future? Try setting the expiry to
  a single day to rule this out.

- Is your certificate using [SHA-1](https://en.wikipedia.org/wiki/SHA-1) for its
  `Signature Algorithm`? This is deprecated and rejected by some clients.
  [SHA-256](https://en.wikipedia.org/wiki/SHA-2) should be the default anyway,
  but you can force it by adding `-sha256` to the `openssl x509` commands. Check
  `default_md` in your OpenSSL global configuration (see below).

- Is your domain permitted according to the `nameConstraints` you configured for
  the root CA? This issue will be displayed as
  `SEC_ERROR_CERT_NOT_IN_NAME_SPACE` in Firefox. Chrome and Safari display
  generic errors.

- Are you using a wildcard? It must be listed as the `CN` _and_ included in the
  Subject Alternative Names. It must also have at least 1 non-wildcard and
  non-Top-Level-Domain component (browsers reject broad wildcards like `*.com`,
  `*.co.uk`, `*.local`, etc.).

Also check the root certificate for similar issues.

If you are getting unexpected values in your certificates, you may have an
unusual [default configuration](https://docs.openssl.org/4.0/man5/config/) set
in `/etc/ssl/openssl.cnf`).

As a comparison, this guide was tested with the following global configuration
(the default for macOS), and also with the Raspberry Pi OS default configuration
(which is substantially larger):

```ini
[ req ]
#default_bits          = 2048
#default_md            = sha256
#default_keyfile       = privkey.pem
distinguished_name     = req_distinguished_name
attributes             = req_attributes

[ req_distinguished_name ]
countryName            = Country Name (2 letter code)
countryName_min        = 2
countryName_max        = 2
stateOrProvinceName    = State or Province Name (full name)
localityName           = Locality Name (eg, city)
0.organizationName     = Organization Name (eg, company)
organizationalUnitName = Organizational Unit Name (eg, section)
commonName             = Common Name (eg, fully qualified host name)
commonName_max         = 64
emailAddress           = Email Address
emailAddress_max       = 64

[ req_attributes ]
challengePassword      = A challenge password
challengePassword_min  = 4
challengePassword_max  = 20
```

[`openssl req`]: https://docs.openssl.org/3.5/man1/openssl-req/
[`openssl x509`]: https://docs.openssl.org/3.5/man1/openssl-x509/

[^section-name]:
    You can rename this to (almost) anything as long as both locations match.
    The name you pick is not included in the certificate or key. OpenSSL's
    configuration format uses this syntax as a simple way to achieve "nested"
    options.

[^numbering]:
    These unique numbers are only required due to the format of OpenSSL's config
    file; they do not affect the certificate itself.

[^key-length]:
    Browsers currently recommend a minimum of 3072-bit keys for CA certificates
    to ensure security. Self-signed certificates do not need to meet this
    standard, but it is a good idea.

[^days-limit]:
    The
    [CA Browser forum](https://cabforum.org/working-groups/server/baseline-requirements/requirements/)
    requires that real CA certificates are not valid for more than 200 days,
    with the limit going down to 100 days on 2027-03-15 and 47 days on
    2029-03-15, so some browsers or operating systems may refuse to accept
    certificates which exceed these limits. Notably, Safari / Mac / iOS will
    refuse self-signed certificates if any certificate in the chain is valid for
    more than 825 days, with the message "certificate is not standards
    compliant". Chrome and Firefox do not appear to have an upper limit on what
    they will accept.

[^des]:
    The name `-nodes` ("no DES") refers to the
    [DES algorithm](https://en.wikipedia.org/wiki/Data_Encryption_Standard)
    used. In newer versions of OpenSSL, this has been renamed to `-noenc`, but
    some systems (macOS) still require the `-nodes` form, which works in both
    old and new versions.

*[CA]: Certificate Authority

*[CSR]: Certificate Signing Request

*[DES]: Data Encryption Standard

*[mTLS]: Mutual Transport Layer Security

*[RSA]: Rivest–Shamir–Adleman

*[SHA]: Secure Hash Algorithm

+[Rivest;Shamir;Adleman;scriptable;LibreSSL]
