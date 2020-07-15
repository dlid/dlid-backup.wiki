
Gather data from a Collector ([[Filesystem|Collector - FileSystem]], [[MySQL|Collector - MySQL]]) and send to a Target ([[Filesystem|Target - FileSystem]], [[Firebase|Target - Firebase]], [[FileStation|Target - FileStation]])

    dlid-backup 
      run|preview|dry-run
      -s:[collector-type-name]
      -s.[collector-option]=[value]
      -t:[target-type-name]
      -t.[target-option]=[value]

Example

    dlid-backup -s:mysql -s.username=root -s.password=helloworld -t:filesystem -t.folder="E:\Backup\"

TBD...
