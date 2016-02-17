# Accessing The Research Data Storage Server

SSH server: ssh.rd.ucl.ac.uk

Login: use your UCL login credentials



Space quota: 10TB soft, 12TB hard

Max files: 1 million
Your group name: rd0044 

Location of your storage area: /rd/live/ritd-ag-project-rd0044-dshol61/

Location of your home areas: /mnt/gpfs/UCL/homedirs/<UCL ID>/

Space in your individual home areas: 500MB soft, 1GB hard



Recommended software: http://www.coreftp.com/

UCL Access guide: https://www.ucl.ac.uk/isd/services/research-it/research-data/storage/access-guide

# Adding workstations folders to be backed up

Workstation folders can be set to automatically cloned to the UCL Research Data Storage account. This is currently set to happen at 11pm every day.

To add a folder to be backed up, edit the file '_/home/eit/data-backup-scripts/folders-to-backup.txt_'

The first column is the source file, the second column is the name of the destination folder name.

_/home/tom /Workstation-backup/Tom-home-folder/_

will back up the data in _/home/tom_ (**note no '/' at the end**) on the workstation, to the folder _/Workstation-backup/Tom-home-folder/_ (**note there IS a '/' at the end**) on the Research Data server.  

**N.B.** If you delete a file on the workstation, the backup will also be deleted! If you want to keep a separate copy of data somewhere, you should upload it separately using CoreFTP etc.



