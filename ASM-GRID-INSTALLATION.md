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
6. Create the DirectorieS Oracle Database installation
    mkdir -p /u02/app/oracle
    mkdir -p /u02/app/oracle/product/19.0.0/dbhome_1
    chown -R oracle:oinstall /u02
  
<img width="1316" height="175" alt="image" src="https://github.com/user-attachments/assets/349b93d5-6940-43d7-8281-f028b65ebe56" />
7. Create the Directories for Oracle Grid installation
    mkdir -p /u02/app/grid
    mkdir -p /u02/app/grid/product/19.0.0/grid_home
    chown -R grid:oinstall /u02/app/grid
    chmod -R 775 /u02/app/grid
<img width="1355" height="275" alt="image" src="https://github.com/user-attachments/assets/aa09a443-645f-4af6-b9fd-b938d47068e5" />
           
                                        _  PART 2_
8. Unzip 19c grid software under grid home
   df -h
   cd /media/sf_downlods
   unzip linuxx64_12201_grid_home.zip -d /u01/app/grid/product/19.3.0/grid_home
<img width="1917" height="772" alt="image" src="https://github.com/user-attachments/assets/aa6d23f6-ce24-48e0-aa0d-0b7bf82bef26" />
9. Configure Oracle ASM
   oracleasm configure -i
  Default user to own the driver interface []: grid
  Default group to own the driver interface []: dba
  Start Oracle ASM library driver on boot (y/n) [n]: y
  Scan for Oracle ASM disks on boot (y/n): y
  Writing Oracle ASM library driver configuration: done
<img width="1387" height="612" alt="image" src="https://github.com/user-attachments/assets/b778628f-32bf-4680-aa72-bc57ad8b5bc5" />
10. Add 30GB Harddisk
    Add 30 GB HDD to virtual machine which we will use to create 3 partitions of 10 GB each for our ASM
    disks. Open Virtual machine &gt;&gt; Settings &gt;&gt; Storage &gt;&gt; Controller: SATA &gt;&gt; Create new disk
<img width="732" height="571" alt="image" src="https://github.com/user-attachments/assets/1b65c705-6860-4b29-a1d2-6b0c4a4217c9" />
<img width="947" height="822" alt="image" src="https://github.com/user-attachments/assets/5ea2b7d9-f088-435e-8c67-050ade5355fb" />
<img width="967" height="845" alt="image" src="https://github.com/user-attachments/assets/9002d571-e314-4c78-b434-f25b0d7e3f8e" />
<img width="962" height="822" alt="image" src="https://github.com/user-attachments/assets/9ec6f41c-71d4-451e-b0dd-c3b4aebe75ea" />
11. Start virtual machine and login as root user to format the newly added disk
    fdisk -l
    In the above output the/dev/sdb is not yet formatted. Let&#39;s create 3 partitions on sdb
    fdisk /dev/sdb
<img width="1150" height="797" alt="image" src="https://github.com/user-attachments/assets/58a637bb-6281-4182-a8ca-9a33ce74b9d3" />
    n     to create new partition
    enter
    enter
    enter
    +10G
    n
    enter
    enter
    enter
    +10G
    n
    enter
    enter
    enter
    enter
    w     to save partition table

<img width="1031" height="727" alt="image" src="https://github.com/user-attachments/assets/b38da30b-62fe-46c5-bc96-67d6fa55fb64" />
<img width="807" height="722" alt="image" src="https://github.com/user-attachments/assets/dfea8885-d081-40cd-ad8d-c2d8859d2425" />
12. Create separate ASM Disk for each partition
    oracleasm createdisk CRS1 /dev/sdb1
    oracleasm createdisk DATA1 /dev/sdb2
    oracleasm createdisk FRA1 /dev/sdb3
<img width="1322" height="636" alt="image" src="https://github.com/user-attachments/assets/da01210e-85d5-4560-89ba-b39fd434db4a" />
13.Install Grid Software
   cd /u02/app/grid/product/19.0.0/grid_home
   ll
  ./gridsetup.sh
<img width="800" height="617" alt="image" src="https://github.com/user-attachments/assets/9e956a7a-243d-47df-b3b7-88938fff6c13" />
<img width="800" height="636" alt="image" src="https://github.com/user-attachments/assets/77f9baa2-adc3-4223-9b7c-49bdd3e6ac1d" />
<img width="796" height="637" alt="image" src="https://github.com/user-attachments/assets/081f2450-f47d-4727-b33d-343e248859ec" />
<img width="782" height="625" alt="image" src="https://github.com/user-attachments/assets/bf4f9f4f-d19e-4f5a-b4af-a918619dad16" />
<img width="810" height="615" alt="image" src="https://github.com/user-attachments/assets/944e5d5c-8990-4b80-93f4-c7f6663bc707" />
<img width="837" height="635" alt="image" src="https://github.com/user-attachments/assets/40d43b84-570f-4c9a-8291-3bb51740b9ea" />
<img width="786" height="610" alt="image" src="https://github.com/user-attachments/assets/6760e64f-73d9-4d78-8aa3-f464cb0060a4" />
<img width="810" height="602" alt="image" src="https://github.com/user-attachments/assets/3ccdaeb4-0bb9-4b02-8aff-777d10297b54" />
<img width="801" height="607" alt="image" src="https://github.com/user-attachments/assets/f1f42a3e-673a-4d3f-b699-72a116122f0f" />
<img width="837" height="636" alt="image" src="https://github.com/user-attachments/assets/a73c5c38-d74b-47d4-bf1a-ddc6c033e635" />
<img width="802" height="637" alt="image" src="https://github.com/user-attachments/assets/e52dae49-10d0-4bf7-902c-3a5ebdacb640" />
<img width="806" height="630" alt="image" src="https://github.com/user-attachments/assets/9dc3fb64-0a6b-4bc2-aba6-28ecb4dfade8" />
<img width="1795" height="160" alt="image" src="https://github.com/user-attachments/assets/85410def-76e3-4005-9cf9-acb4aad29386" />
<img width="871" height="627" alt="image" src="https://github.com/user-attachments/assets/70d651a2-af6f-44ef-ab34-d493fb1d3c5c" />
<img width="815" height="602" alt="image" src="https://github.com/user-attachments/assets/19623266-3b02-4779-ab48-b894fc2272d8" />
<img width="790" height="617" alt="image" src="https://github.com/user-attachments/assets/35c1f80b-aba4-4fa4-8dd3-1feece4e1daa" />





