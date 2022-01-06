# For whom
For those who are curious about what on earth happens for SSL connection using certificates.

# Terms
    Name	        Type	        Desc
1.	TLS	            Protocol	    Transport Layer Security (TLS), the successor of the now-deprecated Secure Sockets Layer (SSL), latest version v1.3	Application
2.	SSL	            Protocol	    The layer upon TCP to do secure connection	Application
3.	HTTPS	        Protocol	    An extension of the HTTP, as HTTP over TLS/SSL	Application
4.	PKI	            Framework	    Public key infrastructure is a set of roles, policies, hardware, software and procedures needed to create, manage, distribute, use, store and revoke digital certificates and manage public-key encryption.	N/A
5.	X509	        Standard	    Standard for public key certificates to implement the cert part of PKI
6.	CA	            Org	            Certificate authority, the cert issuer, the final trusted CA is called root CA.
7.	PEM	            Data format,	Privacy Enhanced Mail, human friendly file format for the X509 certificate
8.	DER	            Data format,	Distinguished encoding rules, format to encode the X509 certificate into raw binary data (for transmission use)
9.	CER	            Suffix,	        Just file suffix, 'cert', or crt, cert, etc.
10.	ASN.1	        Data protocol,	Abstract Syntax Notation no.1 the final data structure protocol for the certificate file
11.	OPENSSL	        tools,	        Well, you must know this, including priv/pubkey, asymmetric,, etc.
# Simple what-how by Out-of-band (OOB) authentication cases