1. To check it is archive mode on or not. so command is -
<img width="1230" height="841" alt="image" src="https://github.com/user-attachments/assets/19631d90-cb0e-4551-b08f-0ecee0911d13" />
2. to check recovery area . so command is -
<img width="1276" height="387" alt="image" src="https://github.com/user-attachments/assets/579386e5-902b-4c26-9c9c-cede6ec2e83d" />
3. to do the backup you want to use !rman or . oraenv - orcl - then rman  noe you can she the rman promt 
   RMAN>connect target;
   RMAN>list backup;                  now you can she there is any backup or not

<img width="1330" height="777" alt="image" src="https://github.com/user-attachments/assets/4c1ac656-d81d-4fcb-90ce-b85cf4b6c43e" />
4. to delete the previous backup command is - delete backup;
<img width="1662" height="781" alt="image" src="https://github.com/user-attachments/assets/313116dc-023c-4c2b-b926-2413fe824440" />
5.to start a new backup. so command is - backup database plus archivelog;
<img width="1741" height="837" alt="image" src="https://github.com/user-attachments/assets/dc9245b3-5f77-4c3e-9c1b-708050c3d6cd" />
6. to ceck it is backup or not and which time its backup .so command is -
<img width="1562" height="577" alt="image" src="https://github.com/user-attachments/assets/acd8c292-5f82-4896-8f8a-d5583f342fb3" />

<img width="1902" height="662" alt="image" src="https://github.com/user-attachments/assets/ae3e4f8d-85ac-46ca-badc-4fbb01c2895d" />
7. first full backup your database.
<img width="1466" height="672" alt="image" src="https://github.com/user-attachments/assets/9c225f9f-efb7-461b-9d24-4a34a576a76f" />
8. next step to see datafile and their names. 
<img width="1701" height="672" alt="image" src="https://github.com/user-attachments/assets/04fd453c-5cf2-43db-890d-eb8833ddc612" />
9. to remove all datafile go to the new terminal and type cd /u01/app/oracle/oradata/ORCL/    then ll
    now you can see the  directory then $rm * .dbf 
<img width="1217" height="762" alt="image" src="https://github.com/user-attachments/assets/d8d9cc1d-10f1-4060-a9fa-0d91dd1b866a" />
10. now you cant not shut down the database, you need to focefully shut down it $shutdown abort;
     when you startup it again it will showing upto mount mode not open mode becouse datafile is loss.
<img width="1310" height="756" alt="image" src="https://github.com/user-attachments/assets/ff2d3e3a-429e-46fc-affc-e973e5e87a05" />
11. now restore database . so command is - RMAN>restore database;
                                           RMAN>recover database;
<img width="1862" height="746" alt="image" src="https://github.com/user-attachments/assets/9d09c9a3-9a81-4f39-9d55-ec02f04d552d" />

12. now your database is open . so command is - RMAN>alter database open;   
                                                RMAN>exit    
                                                sqlplus>conn / as sysdba
                                                sqlplus>select name,open_mode from v$database;
<img width="986" height="717" alt="image" src="https://github.com/user-attachments/assets/8d649ee7-2165-4a67-91fc-dd71636dcc22" />
13. now type $ll it will show all privious file that has been deleted.
<img width="1167" height="442" alt="image" src="https://github.com/user-attachments/assets/3d292527-d764-4607-b7a0-65311738b93e" />
14. create a scenario create a user soham -      then conn to soham user
<img width="1700" height="370" alt="image" src="https://github.com/user-attachments/assets/41f1b01f-09a1-49be-bdc1-ec61da7f4909" />
15. then create a table l1 and insert some values into it=
<img width="1337" height="630" alt="image" src="https://github.com/user-attachments/assets/55ad4a16-8bcf-47ec-9536-117401711b1b" />
<img width="632" height="602" alt="image" src="https://github.com/user-attachments/assets/4f8d2649-467d-4063-ab3d-55762226cf07" /?
16.  then remove user.dbf file from tablespace. so command is - cd /u01/app/oracle/product/19.0.0/dbhome_1/ORCL/ 
     then ll   then rm*.dbf for remove the datafile.
<img width="1417" height="617" alt="image" src="https://github.com/user-attachments/assets/34f5b110-f239-46bd-8f91-54f45c17983a" />

17. then conn to your sys user / so command is - conn sys/as sysdba; then password oracle
     then run some command to remove the user table l1 from buffer_cache area , global_buffer area , shard_pool area.
<img width="1832" height="462" alt="image" src="https://github.com/user-attachments/assets/109889b2-5580-4eb3-bb12-63a9be085588" />

18. then offile the datafile  for restore and recover then conn to !rman target /  then do the datafile online. then        conn soham/oracle.  now can she the table . so command is - select * from l1;
<img width="1886" height="742" alt="image" src="https://github.com/user-attachments/assets/3e5f09d2-8177-4b23-8d08-ea2d3f4089d3" />
<img width="1376" height="806" alt="image" src="https://github.com/user-attachments/assets/c864d712-ce2e-4342-aa71-1f3f5739dfc3" />








