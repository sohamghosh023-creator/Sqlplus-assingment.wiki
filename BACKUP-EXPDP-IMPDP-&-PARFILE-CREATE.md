1.go to root user and create a new directory /u05/expdp, then give it permission
<img width="1355" height="478" alt="image" src="https://github.com/user-attachments/assets/d20d598c-93c6-421d-8a88-2d52611b8489" />
2. then set your environment and create a directory sha and grant it read.write permission.
<img width="1378" height="693" alt="image" src="https://github.com/user-attachments/assets/7ee48954-7fd7-45a1-a9d0-9b0f606cf0c9" />
<img width="962" height="250" alt="image" src="https://github.com/user-attachments/assets/e7aa40e8-3d89-4b4a-bac6-4925351e6548" />

3. then create a user scott and give it grant permission for create table ,sessions and conn with scott user
<img width="1797" height="508" alt="image" src="https://github.com/user-attachments/assets/6f59b8ac-f90e-40b8-87c8-73fbb1337f72" />
4. then create a employee table and insert the values then commit.
<img width="932" height="98" alt="image" src="https://github.com/user-attachments/assets/dbfad40a-41de-41fd-8cd2-b80aa98c1622" />
<img width="1372" height="767" alt="image" src="https://github.com/user-attachments/assets/ea29c1c3-aabf-4142-9a9b-38d7d3be2588" />
5. then exit conn to sqlplus / as sysdba and run this expdp script
<img width="1910" height="767" alt="image" src="https://github.com/user-attachments/assets/4b7df0be-8b4a-4416-9339-ac2fbf63f8ad" />
6.then copy at schemas level 
<img width="1768" height="745" alt="image" src="https://github.com/user-attachments/assets/056cf471-0f82-4dee-908f-09194f809f12" />
7. then full backup expdp. so command is -
<img width="1652" height="776" alt="image" src="https://github.com/user-attachments/assets/662bc841-fe97-413d-bedd-41c56709816e" />
8. then cd /u05/expdp  then pwd then ll now you can see the files 
<img width="1595" height="402" alt="image" src="https://github.com/user-attachments/assets/5f36d4cd-7f74-4601-a904-fb0e992485b5" />

9. now create a parfile and give it permission and then ll . so command is - vi full_prod.par
<img width="1707" height="658" alt="image" src="https://github.com/user-attachments/assets/96534ce5-10f2-41bf-a648-2833535b356d" />
<img width="776" height="771" alt="image" src="https://github.com/user-attachments/assets/24cebac0-ca49-422e-970c-9f26b390b50b" />
10. now drop the scott.employee table. then run impdp script.
<img width="1800" height="777" alt="image" src="https://github.com/user-attachments/assets/64990f09-6641-40ad-9580-1e0d382c9627" />
11. then go to oracle root directory su - oracle then run impdp script-if it is shoeing you error. maybe maybe the                  file alredy exist so you do -rm /u05/expdp/tbs_users_prod.dmp 
                       then -expdp system/oracle parfile=/u05/expdp/full_prod.par
<img width="1586" height="690" alt="image" src="https://github.com/user-attachments/assets/faf9318e-361e-4ef3-9878-46ca6fdd812b" />

                              
