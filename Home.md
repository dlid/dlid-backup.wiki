Welcome to the dlid-backup wiki!

`dlid-backup new <configfile>`

Starts a guide that will create a new target and a new job in a config file

If the config file exists the user will be prompted to create a new job or target.

```
Welcome to the configuration file wizard.

TARGET
***************************

Target Type (firebase): 
Target Name (default):
Firebase keyFilename (firebase-sdk.json): 
Firebase bucket: mybycket.appstore.com
Firebase projectId: 'someid'
Firebase basePath (optional): 

Your target is created. Make sure to download your Firebase json fromthe firebase console
  https://console.firebase.google.com/
Save the file as firebase-sdk.json

JOB
**************************
Job Type (mysql or folder): 
Job Name (job-1): 
Target (default): 
Date format (YYYY-MM-DD): 
Archive Name ({date}-mysql.zip): 
MySQL Dump filename ({database}): 
```

