                                           _ PART - 1_

1.Connect to OEL server 7.9 and install the below packages.
   first login to root user and run
     . yum install -y oracle-database-preinstall-19c
       yum -y install oracleasm*
       yum -y install kmod-oracleasm*
<img width="1152" height="805" alt="image" src="https://github.com/user-attachments/assets/92de740e-5774-4c61-8c9b-0cc6f9a9ec43" />
<img width="1887" height="740" alt="image" src="https://github.com/user-attachments/assets/b7208e60-e0e0-4c3a-a79a-ba07dd416675" />
<img width="1891" height="792" alt="image" src="https://github.com/user-attachments/assets/bbf68ea6-55ef-4dce-ad17-c1d2adfa86b6" />
2. add os groups
   groupadd -g 54327 asmdba
   groupadd -g 54328 asmoper
   groupadd -g 54329 asmadmin
<img width="1080" height="237" alt="image" src="https://github.com/user-attachments/assets/34bd1b9a-b1e9-4e72-8743-ceb1660bb1f5" />
3. Addasmdba as secondary group to Oracle user
   usermod -a -G asmdba oracle
<img width="1082" height="95" alt="image" src="https://github.com/user-attachments/assets/e18e9691-2786-4683-a72b-d5246758640a" />
4. Create Grid User
   useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid
<img width="1710" height="155" alt="image" src="https://github.com/user-attachments/assets/c4beb464-5a1e-44c4-a8e8-65271ed52e19" />
5. Change the password for Oracle and Grid user
   passwd oracle
   passwd grid
<img width="1186" height="512" alt="image" src="https://github.com/user-attachments/assets/bf0a98bd-2fbb-4b84-92ee-4a86047ae455" />

                            _ PART - 2_