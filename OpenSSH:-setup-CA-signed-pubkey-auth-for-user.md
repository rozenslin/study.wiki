# Prepare the keys
* create/prepare the cert key, this is the CA cert to sign your keys:
``` shell
rozen@gondolin:~$ ssh-keygen -f ca_user_key -t rsa -b 1024
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in ca_user_key.
Your public key has been saved in ca_user_key.pub.
The key fingerprint is:
SHA256:deD8jahUJ7...hIXOufK9P7OAHuiMHtTxQ rozen@gondolin
The key's randomart image is:
+---[RSA 1024]----+
|          .      |
|         o o  . o|
|          * E. * |
|         + B.Oo +|
|       .S....+.+|
|       .oo.=.=.o.|
|        .+.o=.+. |
|        . o.+.oo |
|           ..o*=.|
+----[SHA256]-----+
rozen@gondolin:~$ ls ca_user_key*
ca_user_key  ca_user_key.pub
```
* create/prepare the user key, this is the key for user pubkey login thru ssh:
``` shell
rozen@gondolin:~$ ssh-keygen -f id_rsa -t rsa
...
rozen@gondolin:~/.ssh$ ls id_rsa*
id_rsa  id_rsa.pub
```
* now sign the user pubkey with the CA private key, to generate a CA-signed user pubkey:
``` shell
rozen@gondolin:~/.ssh$ ssh-keygen -s ./ca_user_key -I user_rozen -n rozen -V +52w ./id_rsa.pub
Signed user key id_rsa-cert.pub: id "user_rozen" serial 0 for rozen valid from 2019-07-03T15:47:00 to 2020-07-01T15:48:19

rozen@gondolin:~/.ssh$ ls -alh id_rsa-cert.pub
-rw-r--r--. 1 rozen rozen 1.2K Jul  3 15:48 id_rsa-cert.pub
```
# setup the openssh server and client side
## for sshd (server side), setup sshd_config to use the public CA cert key, and copy the content of the previously generated CA pubkey into it, then restart sshd.
``` shell
rozen@gondolin:$ sudo cat /etc/centrifydc/ssh/sshd_config |grep Trust
TrustedUserCAKeys /etc/ssh/ca_user_key.pub

rozen@gondolin:~$ cat ca_user_key.pub >> /etc/ssh/ca_user_key.pub
```
## for ssh (client side), put the generated user keys under its ~/.ssh dir, check the permissions:
``` shell
rozen@angband:~$ ls -alh .ssh/id_rsa*
-rw-r--r-- 1 root  root  1.7K Jul  3 15:33 .ssh/id_rsa
-rw-r--r-- 1 rozen rozen 1.2K Jul  3 16:08 .ssh/id_rsa-cert.pub
```
# now all done, try the ssh for (user rozen from host ab to host go)
``` shell
rozen@angband:~$ ssh go
Red Hat Enterprise Linux Server release 6.7 (Santiago)
Kernel 2.6.32-754.el6.x86_64 on an x86_64

Last login: Wed Jul  3 16:08:43 2019 from 172.27.10.197
rozen@gondolin:~$
```
# server log
``` 
...
Accepted publickey for rozen from 172.27.10.197 port 51489 ssh2: RSA-CERT SHA256:RnvfxxxbwRJ5PBIkQgFwl9kUShqbwkDseQ ID user_rozen (serial 0) CA RSA SHA256:deD8jahxxxK9P7OAHuiMHtTxQ
```
# Explained
* the common pubkey auth is, using prev keys as example, put the content of pubkey, aka, id_rsa.pub into server's $USER/.ssh/authorized_keys2, and client side keeps the id_rsa priv key, to do the pubkey auth
* such ca-signed pubkey auth way is: 
** client keeps the user priv key, aka, id_rsa
** client represents the CA-signed user pubkey, aka, id_rsa-cert.pub to server
** server uses its saved CA-pubkey, aka, the key ca_user_key.pub stored in its /etc/ssh/ca_user_key.pub to verify and get the user pubkey, aka, id_rsa.pub from that  id_rsa-cert.pub  got from client
** now server will use the deciphered  id_rsa.pub to work with client to complete the common pubkey auth.
** so the main benefit is: **you don't need to copy and add for each user's pubkey into ssh server, so far as server has CA pub key and client has user's priv key + CA-signed pubkey**.
** besides, similarly, you can also setup CA-signed hostbased auth.
