First import database from geonames.org

if the database exists locally, it can be transferred with the scp line. First make backup following this script belows, if link is not available then see reference bellow:
https://github.com/dublinbranch/serverConfig/blob/master/myBackup.sh

use this command to upload database schema
```
find . -type f -name "*schema*" -print0 | xargs -0 -n1 -P4 sh -c 'cat $0 | mysql -u username -puserpassword! geonames '
```

then use this command to upload database data
```
find . -type f -name "*data*" -print0 | xargs -0 -n1 -P4 sh -c 'cat $0 | mysql -u username -puserpassword! geonames '
```
sh executable to create backup
remember that 

```nginx sh
#script for backup purposes 
#!/bin/bash
user="root"
#pass="-p blablabla"
pass=""
host="localhost"
#verbose mode
#set -x

dat=$(date +%Y-%m-%d_%H-%M)
path="/srv/backup/mysql/$dat"
#silently create a new folder if needed
mkdir -p "$path"

#in for db change database names here
for db in       dbname ; do
  tables=$(mysql -u $user $pass -h $host --batch -N -e "select table_name from information_schema.tables where table_type='BASE TABLE' and table_schema='$db';")
  views=$(mysql -u $user $pass -h $host --batch -N -e "select table_name from information_schema.tables where table_type='VIEW' and table_schema='$db';")

  #events
  #echo "events-$db"
#here remember that | xz -6 -T 4 > is for compression, remove if you dont need to use compression
  mysqldump -u $user $pass -h $host --no-tablespaces --no-create-db --no-create-info --no-data --events --routines --triggers --skip-opt $db > $path/$db.events.sql

  # backup all items as separate files
  for table in $tables; do
    #echo "table-$db.$table"
    mysqldump -u $user $pass -h $host --no-tablespaces --single-transaction --no-data --opt --skip-add-drop-table $db $table > $path/$db.$table.schema.sql
  done

  for table in $tables; do
    #echo "table-$db.$table"
    mysqldump -u $user $pass -h $host --no-tablespaces --single-transaction --no-create-info --extended-insert --quick --set-charset --skip-add-drop-table $db $table | xz -6 -T 4 > $path/$db.$table.data.sql.xz
  done

  for view in $views; do
    #echo "view-$db.$view"
    mysqldump -u $user $pass -h $host --no-tablespaces --single-transaction --opt --skip-add-drop-table $db $view > $path/$db.$view.view.sql
  done

done

#now copy on OVH ftp as a backup, or wherever is wanted
#rsync --ignore-existing --delete -rz --inplace /srv/backup/mysql    /mnt/ovhBackup/

#delete old stuff
find /srv/backup/mysql/ -mtime +5 -delete

#TO reload data check the myRestore.sh script
       
       
UPDATE admin1CodesAscii SET 
country = SPLIT_STRING(code, '.', 1),
admin1 = SPLIT_STRING(code, '.', 2);

```

Extra code - to make enbetter genonames
```mysql
ALTER TABLE `admin1CodesAscii`

ADD `country` char(2) COLLATE 'ascii_general_ci' NOT NULL FIRST,
ADD `admin1` char(12) COLLATE 'ascii_general_ci' NOT NULL AFTER `country`;

CREATE FUNCTION SPLIT_STRING(str VARCHAR(255), delim VARCHAR(12), pos INT)
RETURNS VARCHAR(255)
RETURN REPLACE(SUBSTRING(SUBSTRING_INDEX(str, delim, pos),
       CHAR_LENGTH(SUBSTRING_INDEX(str, delim, pos-1)) + 1),
       delim, '');
```