Welcome to the togoid-config wiki!


## Upload tsv to S3 triggering the AWS RDS update

```
cd /data/togoid/git/togoid-config
export TOGOID_UPDATE_TXT=/tmp/togoid-update.txt
rake aws:update
```