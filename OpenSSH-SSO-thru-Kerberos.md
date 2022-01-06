# What is SSO
* Note this is based on the [Kerberos](https://github.com/rozenslin/study/wiki/Notes-for-the-Kerberos) and [OpenSSH](https://github.com/rozenslin/study/wiki/OpenSSH-basic-(TBD)) basics.
* Single-Sign-On is handy feature for login-jump
* The Scenario: 
  * When user logins into Linux thru ssh, user needs to go thru tedious authentication
  * Now if he needs to jump into another machine thru ssh, SSO will do the no-passwd auth login for him on and on, instead of doing auth by himself again and again.
## The SSO in OpenSSH thru GSSAPI/Kerberos
* GSSAPI (Generic Security Services API) is a protocol for applications to communicate securely, and for OpenSSH it supports the GSSAPI thru the implementation of Kerberos service based on **rfc4462 and rfc8372**
## Steps matching SSO with Kerberos ones
### User's initial auth in ssh thru gssapi/kerberos
1. suppose, user logins into Linux system, which has the required user identity management tools/libs installed and configured, aka, the specialized NSS/PAM installed and configured, to cowork with the identity resource service including the KDC.
2. ssh client doing host key exchange with server: sshd, as well as crypto/algorithm negotiation, when all fine, will gen a session key to encrypt all traffic btwn them
3. ssh client will start auth process by a ssh-userauth request
3. sshd will call into local NSS callings to validate the user, if success
4. sshd will call into local PAM, mainly pam_authenticate() sys routine to do PAM/kbdint/ChallengeResponse auth for the user, which will do auth (prompt questions and take input answer) for the user 
   1. the PAM provider will prompt to get user passwd, then based on such user+client info, it will call into gssapi/krb API to do the steps of AS_REQ/AS_REP/TGS_REQ/TGS_REP/AP_REQ/AP_REP from the current KDC (aka, the kerberos service provider from such PAM)
   2. when all success, user got authed, and the credential including the fetched TGT will be stored locally in cache.
### User's jump to second machine
1. second machine shall be within same user identity management configured
2. ssh supports the SSO thru the auth method of 'gssapi-with-mic', it can be original 'with-mic' or improved 'gssapi-keyex'
3. the original 'with-mic' way is:
  1. it still needs the initial client-server key exchange step
  2. then if client requires the 'gssapi-with-mic' authmethod, server will work with client to go thru
     1. get and check to negotiate the gss mechs, gss oids, etc
     2. the server will init the gss context
     3. then client will wrap the user cred including the tgt into the gssapi token (again, by gssapi calling too)
     4. server will call gss to accept the received token/context
     5. then server will 'build the mic' with the data, and call gss to check them (gss verify the mic) to ensure the encrypted data correct
     6. finally server will call gss/krb to verify 'user ok for login', aka, verify the user credential with KDC, when all success, user got login, with credential refreshed/stored in second machine too
   3. the second SSO is improved as 'gssapi-keyex', which will do the gss key exchange in the host-key exchange step, this will do host-client key exchange as well as client/user token transfer together in same step, so even securer and quicker than the normal 'with-mic'
     1. note such way is wrapped under the 'with-mic' method, which is the standard auth method in stock openssh.
