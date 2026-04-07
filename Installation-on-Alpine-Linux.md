# Draft

Install the system via setup-alpine in sys mode and setup udev using setup-devd.

```shell
doas setup-devd
doas reboot
doas apk add curl
curl https://packages.ulbricht.casa/api/packages/linux-yogabook/alpine/key | doas tee /etc/apk/keys/linux-yogabook@1b55d258b86d55753606ce23d6706d0798ca1286aca6a776525441e50b0aad4a.rsa.pub
cat <<EOF | doas tee /etc/apk/repositories
https://dl-cdn.alpinelinux.org/alpine/edge/main
https://dl-cdn.alpinelinux.org/alpine/edge/community
https://packages.ulbricht.casa/api/packages/linux-yogabook/alpine/edge/yogabook
EOF
doas apk update
doas apk upgrade
doas apk add linux-yogabook linux-yogabook-doc linux-yogabook-dev yogabook-support yogabook-support-openrc yogabook-keyboard yogabook-keyboard-openrc alsa-ucm-conf-yogabook
```