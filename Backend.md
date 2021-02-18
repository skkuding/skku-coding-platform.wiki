```shell
# 경로: skku-coding-platform/backend/
> echo $(cat /dev/urandom | head -1 | md5sum | head -c 32) > data/config/secret.key
```