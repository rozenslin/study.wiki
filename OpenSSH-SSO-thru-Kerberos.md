# What is SSO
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
### now if user wants to jump from current machine into second machine
1. second machine shall be in same service env too, with same user identity service provided.
2. the current machine will forward the TGT to second one
3. then the second machine sshd will do the work of GSSAPI, and will not need to go thru the steps of AS_REQ and TGS_REQ again, since TGT already got, it will proceed to verify 
