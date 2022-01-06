# For whom
For those who are curious about what on earth happens for SSL connection using certificates.

# Terms
    Name         Type         Desc
    TLS          Protocol     Transport Layer Security (TLS), the successor of the now-deprecated Secure Sockets Layer (SSL), latest version v1.3   Application
    SSL          Protocol     The layer upon TCP to do secure connection    Application
    HTTPS        Protocol     An extension of the HTTP, as HTTP over TLS/SSL    Application
    PKI          Framework    Public key infrastructure is a set of roles, policies, hardware, software and procedures needed to create, manage, distribute, use, store and revoke digital certificates and manage public-key encryption.   N/A
    X509         Standard     Standard for public key certificates to implement the cert part of PKI
    CA           Org          Certificate authority, the cert issuer, the final trusted CA is called root CA.
    PEM          Data format Privacy Enhanced Mail, human friendly file format for the X509 certificate
    DER          Data format Distinguished encoding rules, format to encode the X509 certificate into raw binary data (for transmission use)
    CER          Suffix,        Just file suffix, 'cert', or crt, cert, etc.
    ASN.1        Data protocol, Abstract Syntax Notation no.1 the final data structure protocol for the certificate file
    OPENSSL      tools,        Well, you must know this, including priv/pubkey, asymmetric,, etc.# Terms
    Name         Type         Desc
    TLS          Protocol     Transport Layer Security (TLS), the successor of the now-deprecated Secure Sockets Layer (SSL), latest version v1.3
    SSL          Protocol     The layer upon TCP to do secure connection
    HTTPS        Protocol     An extension of the HTTP, as HTTP over TLS/SSL
    PKI          Framework    Public key infrastructure is a set of roles, policies, hardware, software and procedures needed to create, manage, distribute, use, store and revoke digital certificates and manage public-key encryption.
    X509         Standard     Standard for public key certificates to implement the cert part of PKI
    CA           Org          Certificate authority, the cert issuer, the final trusted CA is called root CA.
    PEM          Data format  Privacy Enhanced Mail, human friendly file format for the X509 certificate
    DER          Data format  Distinguished encoding rules, format to encode the X509 certificate into raw binary data (for transmission use)
    CER          Suffix       Just file suffix, 'cert', or crt, cert, etc.
    ASN.1        Protocol     Abstract Syntax Notation no.1 the final data structure protocol for the certificate file
    OPENSSL      Tools        Well, you must know this, including priv/pubkey, asymmetric,, etc.
# Simple what-how by Out-of-band (OOB) authentication cases