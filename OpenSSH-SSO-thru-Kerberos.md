# What is SSO
* single-sign-on is handy feature for login-jump
* A Scenario: 
  * when user login into Linux thru ssh, user needs to go thru tedious authentication
  * now if he needs to jump into another machine thru ssh, SSO will do the no-passwd auth login for him on and on, instead of doing auth by himself again and again.
## The SSO in OpenSSH thru GSSAPI/Kerberos
* GSSAPI (Generic Security Services API) is a protocol for applications to communicate securely, and for OpenSSH it supports the GSSAPI thru the implementation of Kerberos service based on **rfc4462 8372**
## Steps matching SSO with Kerberos ones
### User's initial auth in ssh thru gssapi/kerberos (elaborate this...)
1. ssh client doing host key exchange with server: sshd, as well as crypto/algorithm negotiation, when all fine, will gen a session key to encrypt all traffic btwn them
2. sshd will call into local NSS callings to validate the user, if success
3. sshd will call into local PAM, mainly pam_authenticate() sys routine to do PAM/kbdint/ChallengeResponse auth for the user, which will do auth (prompt questions and take input answer) for the user 
   1. this means the local machine shall have specialize NSS/PAM provider of such user name-resolve and auth (aka, the extra NSS/PAM libs installed and configured), also such provider will co-work with the user identity service (including both info query, auth, and Kerberos service)
   2. the PAM provider will prompt to get user passwd, then based on such user+client info, it will call into gssapi/krb API to do the steps of AS_REQ/AS_REP/TGS_REQ/TGS_REP/AP_REQ/AP_REP from the current KDC (aka, the kerberos service provider from such PAM)
   3. when all success, user got authed, and the credential including the fetched TGT will be stored locally in cache.
### now if user wants to jump from current login machine into another one
1. another machine shall be in same service env too, with same user identity service provided.
2. the current machine will forward the TGT to second one
3. then the second machine sshd will do the work of GSSAPI, and will not need to go thru the steps of AS_REQ and TGS_REQ again, since TGT already got, it will proceed to verify 
