1. first do the full database backup
<img width="1202" height="785" alt="image" src="https://github.com/user-attachments/assets/e8a8c2bd-a1f5-43f8-a6b7-4eded3ff8ea7" />
2. then go to backup set and ll. now you can see the backup files-
<img width="1765" height="217" alt="image" src="https://github.com/user-attachments/assets/9ee3eee0-bef6-4a5f-8098-108b1f3f8c15" />
3. then go to the backupset-  niw you can see the backup files-
<img width="1625" height="642" alt="image" src="https://github.com/user-attachments/assets/06784380-0a7e-4212-9337-9cbf7576d426" />
4. then go to the root section for aceess the shared folder- you can see the backup file it is a spfile 
<img width="1657" height="576" alt="image" src="https://github.com/user-attachments/assets/e67eaff2-3c89-4c19-95b2-f7a6794a5496" />
5. now copy the backup file to /media/sf_downlods then file name
<img width="1262" height="302" alt="image" src="https://github.com/user-attachments/assets/e1ec07b9-d5ca-450f-8de1-52df7e07b41d" />
6. to copy back backup set and send this-  then go back to su oracle
<img width="1270" height="582" alt="image" src="https://github.com/user-attachments/assets/226f544f-6d70-4603-bcde-3d83cc28ff28" />
6. now shut down the first vm box and open vm 2.
7. then go to the root user  and make a directory /u03 and go to the media directory df -h then /media/sf_downlods
<img width="1712" height="662" alt="image" src="https://github.com/user-attachments/assets/e5225a2a-7f33-4896-9515-3cec86f0229a" />
8. then show the backup file - cd /media/sf_downlods then ll and
<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/b1f94974-4791-49ec-9451-d26f975f119f" />
9.  copy the 1st directory to /u03 directory and change the mod permission the login the oracle user
<img width="1390" height="250" alt="image" src="https://github.com/user-attachments/assets/e79bfd73-85f5-43fd-9f7c-e28342eb1d11" />
10. then cd /u03 then ll  now you can see the backup file.-
<img width="1885" height="412" alt="image" src="https://github.com/user-attachments/assets/6bd9dae1-ed53-4bee-b0ed-1ec57d91f655" />
11. then set the enviorment and startup. if it was already created vm then it will show error becouse spfile already                  exist , then you need to remove the spfile. command is- rm -f /u01/app/oracle/19.0.0/dbhome_1/dbs/spfileORCL.ora
then startup nomount.
<img width="1645" height="707" alt="image" src="https://github.com/user-attachments/assets/45a02d91-1f27-4462-8476-1353002524d8" />
12.then restore spfile. so command is - then shut down the database and startup again
<img width="1626" height="500" alt="image" src="https://github.com/user-attachments/assets/f0aa355f-fb2e-4693-a50c-1d4d5062b192" />
13.then create pfile frim spfile, then cat initorcl.ora   them create 3 directory from from dbs location adump file , control file1 and control file2
<img width="1237" height="755" alt="image" src="https://github.com/user-attachments/assets/56c1f8c3-9561-43a2-aae1-76f7a8153d67" />
<img width="1910" height="87" alt="image" src="https://github.com/user-attachments/assets/66c4339f-4416-4d94-abc1-df2efec03e6d" />
14. then restore the control file.  then alter system mount;
<img width="1317" height="490" alt="image" src="https://github.com/user-attachments/assets/9e49a77a-2453-4c93-afe8-89602a9f3f95" />
15. then type a script -RMAN>catalog start with'/u03/2026_07_28/';
<img width="1715" height="821" alt="image" src="https://github.com/user-attachments/assets/049d5205-fa91-4ef9-b9a4-4a6945f103ed" />
16.then restore database. if it is showing error or cannot recover the datafile. then you need to move the redolog files.   then rerun the recover database command.
<img width="1902" height="227" alt="image" src="https://github.com/user-attachments/assets/9eb8d3a6-3549-4056-bd4a-b34732e85c3d" />
<img width="1821" height="667" alt="image" src="https://github.com/user-attachments/assets/942df5f6-45b8-4633-a58f-b327a372d705" />
17. then -alter database open resetlogs; run this script.
<img width="562" height="110" alt="image" src="https://github.com/user-attachments/assets/016ad6cc-d4e6-49f9-8846-5c0ba707ca7b" />
18. now your database is open . you can see the read, write permission
<img width="1097" height="782" alt="image" src="https://github.com/user-attachments/assets/b9d7d190-5061-4bc6-8fa3-6636492fe516" />
