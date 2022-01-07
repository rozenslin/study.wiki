Basic bash script to use call curl for REST API test
``` shell
#! /bin/bash
export PATH=/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/sbin:/sbin
export SERVER='https://mordor.com:443'
export PROXY='http://172.27.10.197:3128'
export HDRS='-H Content-Type:application/json -H X-TZOFF:480'

gen_post_data()
{
    cat <<EOF
    {
      "ConfigSetting": {
        "AuthEnable": "true",
        "ComputerType": "Linux"
      },
      "Version": "123",
      "Vision": {},
      "CredCode": "xxx",
      "FQDN": "100.100.100.100",
      "Name": "0xxxxxxxxxxxxxxxc",
      "OperatingSystem": "rhel_7_9_generic",
      "Overwrite": true,
      "Owner": "",
      "Name": "i-xxxxxxxxxxxxxxxxc",
      "Policy": "{\"AllowLogin\":\"true\"}",
      "Sets": [
        {
          "Name": "grp-A"
        },
        {
          "Name": "grp-B-DEV-C"
        },
        {
          "Name": "global-CS"
        }
      ],
      "Suffix": ""
    }
EOF
}

# do web auth for the session, cred will be saved into cookie
curl  -c ./cookie.jar.pre $HDRS -d @preauth.payload $SERVER/PreAuthAPI -o ./pre.out
curl  -b ./cookie.jar.pre -c ./cookie.jar.auth $HDRS -d @auth.payload $SERVER/AuthAPI -o ./auth.out

# do API calling
curl -v -x $PROXY -b ./cookie.jar.auth $HDRS  -d "$(gen_post_data)" $SERVER/API -o ./calling.out
```