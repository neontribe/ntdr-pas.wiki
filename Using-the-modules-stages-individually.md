## ntdr_ls.py
    ansible all -i "localhost," -c local -m ntdr_ls.py
    ansible -i inventory/cottage-servers br -m ntdr_ls.py
    ansible -i inventory/cottage-servers br -m ntdr_ls.py -a "/var/www/latest"
    ansible -i inventory/cottage-servers br -m ntdr_ls.py -a "/var/www/testing"

## ntdr_get_version.py
    ansible all -i "localhost," -c local -m ntdr_get_version.py -a /home/tobias/workspace/Cottaging/sites/br/
    ansible -i inventory/cottage-servers br -m ntdr_get_version.py
    ansible -i inventory/cottage-servers br -m ntdr_get_version.py -a "/var/www/latest /var/www/testing"

## Fix permissions
    ansible -i inventory/cottage-servers br -m shell -a "sudo ntdrchown /var/www/br_0.1.18"

## Sync files from one dir to another
    ansible -i inventory/cottage-servers br -m shell -a "rsync -a /var/www/br_0.1.16 /home/neonbr"

## Sync files to/from remote host to ntdr-pas server
    ansible all -i "localhost," -c local -m shell -a "rsync -a neon{{ brand code }}@host:/local/path /remote/path"
    ansible all -i "localhost," -c local -m shell -a "rsync -a neon{{ brand code }}@host:/local/path /remote/path"

## Create drushrc.alias on remote
    ansible -i inventory/cottage-servers br -m ntdr_create_drushrc_alias.py -a "/var/www/latest"

## Fetch alias
    ansible all -i "localhost," -c local -m shell -a "rsync -a neon{{ brand code }}@host:/var/www/br_0.1.16/sites/all/drush/ALIAS.alias.drushrc.php ~/.drush"

## Check DB connection
    ansible -i inventory/cottage-servers br -m shell -a "drush -r /var/www/latest sqlq 'show tables'>/dev/null"
    ansible -i inventory/cottage-servers br_live -m shell -a "drush -r /var/www/latest sqlq 'show tables'>/dev/null"

## Create DB conection
    ansible -i inventory/cottage-servers br -m shell -a "mysql-create-user-and-db -u XXX -p XXX -m XXX"

## Dump sql
    ssh neon{{ brand code }}@host drush -r /var/www/latest sql-dump --ordered-dump --structure-tables-key=common --result-file={{ brand code }}-latest.sql

## Upload sql
    drush @ALIAS sqlc < /path/to/sql

## Sync DB from one to another on remote host
    ssh neon{{ brand code }}@host drush -r /var/www/latest sql-sync /path/to/src @self
    ssh neon{{ brand code }}@host drush -r /var/www/latest sql-sync @self /path/to/src

## Sync DB from remote host to ntdr-pas server
    drush sql-sync @REMOTE @LOCAL

## Sync DB from ntdr-pas server to remote host
    drush sql-sync @LOCAL @REMOTE

## Check robots.txt
## Check .htaccess
