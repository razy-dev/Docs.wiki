* chmod 777 / 복구
```console
sudo find / -print0 | xargs -0 stat -c "chmod %a '%n'; chown -h %u:%g '%n';" | \
ssh your.development.machine
```