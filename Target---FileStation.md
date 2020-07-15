With the FileStation target you can save your backup files to a Synology NAS FileStation Server.

    dlid-backup
     -s:filesystem 
     -s.folder=/var/important_configs
     -t:filestation 
     -t.host=https://mynas.customdomainx.net:13014 
     -t.username=backupuser 
     -t.password=123
     -t.folder=/backup/server331
     -t.filename=config_files_{date:yyyy-MM-dd}.zip 
     -t.keep=7 
     -t.keep-match=config_files__*