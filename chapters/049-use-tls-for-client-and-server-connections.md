# Chapter 049 - Use TLS for Client and Server Connections

## What you will learn

- Understand what TLS protects in a Derby network connection.
- Configure the Network Server SSL mode.
- Request an encrypted connection from a JDBC client.
- Distinguish encryption from certificate-based peer authentication.
- Manage certificates and troubleshoot handshake errors.

## 1. Why use TLS?

A Network Client connection carries SQL requests, results, and potentially credentials. Without encryption, a network observer may be able to inspect traffic.

TLS encrypts traffic between the JDBC client and Derby Network Server. Certificate validation helps the client confirm that it reached the intended server. TLS complements Derby authentication and SQL authorization; it does not replace either one.

## 2. Derby server SSL modes

Derby Network Server provides the derby.drda.sslMode property with these modes:

- off: network connections are not encrypted by TLS.
- basic: client connections are encrypted.
- peerAuthentication: encrypted connections also use certificate-based client authentication.

The default is off. The property is static, so restart the Network Server after changing it.

A basic server configuration is:

~~~properties
derby.drda.sslMode=basic
~~~

Configure the server's key material and trust settings using the Java security properties required by your deployment. Keep private keys protected and restrict access to them.

## 3. Request TLS from the JDBC client

A Network Client URL can request basic TLS:

~~~text
jdbc:derby://db-host.internal:1527/libraryDB;ssl=basic
~~~

For peer authentication, configure the corresponding client certificates and use the supported peer-authentication mode. Both client and server settings must agree.

Do not disable certificate validation to make a connection succeed. Fix the trust store, certificate chain, host name, or server configuration.

## 4. Certificates and trust

The server presents a certificate. The client must trust the issuing certificate authority or configured certificate chain. A certificate should be valid for the server's host name and should not be expired.

For mutual or peer authentication, the client also presents a certificate and the server must trust it. Manage client keys separately from server keys where practical.

Keep private keys out of source control and public directories. Protect trust stores and key stores with filesystem permissions and secret management.

## 5. Encryption is not identity by itself

Basic TLS encrypts the connection and lets the client verify the server certificate. Derby user authentication still checks the database user and password. SQL authorization still limits what that user can do.

Peer authentication adds client certificate identity checks, but database user permissions remain important. Use layered controls.

## 6. Network Server setup and restart

Set the server SSL mode in the supported server configuration or startup options for the Derby release. Restart the server after changing static SSL properties.

Verify the server is listening in the expected mode. Test both an encrypted client and a client that attempts an unencrypted connection. The server should accept or reject according to the configured policy.

## 7. Common TLS errors

- Certificate not trusted: add the correct issuing certificate to the client trust configuration.
- Host name mismatch: connect using a host name covered by the server certificate.
- Certificate expired: renew and deploy a valid certificate.
- Protocol mismatch: align supported TLS versions and Java security settings.
- Client certificate rejected: configure server trust for the presented client certificate.
- SSL mode mismatch: align server property and JDBC connection attribute.
- Wrong key password or file permissions: verify protected key material and runtime access.

Collect sanitized logs from both client and server. Do not print private keys or passwords while debugging.

## 8. Certificate lifecycle

Plan how certificates are issued, rotated, and revoked. Replace certificates before expiration, deploy trust changes before server changes where necessary, and test rotation in a staging environment.

A certificate update may require a server restart. Coordinate client and server changes so there is no unexpected outage.

## 9. TLS and backups

Database backups do not necessarily include server certificate files or Java security configuration stored outside the database directory. Protect and back up those assets separately, but do not bundle private keys into public or broadly accessible backups.

## Worked examples

### Example A: Encrypted client connection

The server is configured for basic SSL mode. The client uses ssl=basic and trusts the server's certificate. The JDBC URL still supplies a database name and authentication credentials through protected configuration.

### Example B: Unencrypted attempt rejected

A server requires TLS. A client that connects without the SSL attribute fails to establish a session. Configure the client instead of weakening the server.

### Example C: Peer-authenticated client

The server runs in peerAuthentication mode. Each client has a certificate and private key, and the server trusts the client's certificate authority. Derby user authentication and SQL privileges still apply.

## Exercises with answers

### 1. What does TLS provide for a network connection?

**Answer:** Encryption and certificate-based identity checks according to the configured mode.

### 2. What is Derby's default Network Server SSL mode?

**Answer:** off.

### 3. Does basic TLS replace Derby user authentication?

**Answer:** No. TLS protects the transport; Derby authentication checks the database user.

### 4. What does peerAuthentication add?

**Answer:** Certificate-based authentication of the client as well as encrypted communication.

### 5. What should you do when a certificate host name does not match?

**Answer:** Connect using the correct host name or deploy a certificate valid for the intended host. Do not disable validation.

### 6. Why keep private keys out of source control?

**Answer:** Anyone with access to the repository could impersonate a trusted endpoint or client.

### 7. What should be coordinated when a certificate is rotated?

**Answer:** Server deployment, client trust configuration, restarts if required, and a staging test before production.

## Coding challenge: Configure a TLS connection plan

Write a server property and client URL for basic encrypted communication. List three checks to perform before production.

### Solution

Server property:

~~~properties
derby.drda.sslMode=basic
~~~

Client URL:

~~~text
jdbc:derby://db-host.internal:1527/libraryDB;ssl=basic
~~~

Production checks:

1. The client trusts the server's current certificate and the certificate host name matches.
2. Derby user authentication and SQL authorization are enabled and tested separately.
3. Certificate rotation, server restart, and failure behavior are tested in staging.

The Network Server must be restarted after changing the static SSL mode property.

## Chapter recap

- TLS protects the client-server network connection.
- Derby SSL modes include off, basic, and peerAuthentication.
- The default is off, and changing the static server property requires a restart.
- Clients must trust the server certificate and use a matching SSL mode.
- Authentication and SQL authorization remain necessary.
- Protect keys, plan certificate rotation, and test errors before production.
