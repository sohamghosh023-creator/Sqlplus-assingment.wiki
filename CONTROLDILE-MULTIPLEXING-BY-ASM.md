 1. first you need to add 1 disk in SATA 
     then login to root user and do - fdisk -l     to see the disk added or not  now you should see this-
     Disk /dev/sdc: 21.5 GB, 21474836480 bytes, 41943040 sectors
<img width="1032" height="816" alt="image" src="https://github.com/user-attachments/assets/495df267-e2cb-4a55-96e8-ac468828a883" />
     then you need to create the disk 
<img width="1132" height="522" alt="image" src="https://github.com/user-attachments/assets/f85a75be-e7da-4068-a89b-f7992eb7fefc" />
<img width="833" height="632" alt="image" src="https://github.com/user-attachments/assets/d5625a20-e6ee-4fc3-847d-f3360c0092a4" />
   then init 6
2. login to grid user and go to the bin directory "/u01/app/grid/produxt/19.0.0/grid_home/bin 
   then run the ./asmca
  it would show this page click on the disk group > right clicl on disk group > create > DATA1 > choose extarnal/none >
  check the box you can see the full path of the DATA1 > ok  
   it will create the disk group / if you forgot to run asmca   then login to the grid home set your enviorement 
    sqlplus / as syasm    then simply run this two command -
                            select path, header_status, total_mb from v$asm_disk;
                            CREATE DISKGROUP DATA1 EXTERNAL REDUNDANCY DISK '/dev/oracleasm/disks/DATA1';
      
<img width="985" height="632" alt="image" src="https://github.com/user-attachments/assets/3941262e-fdf1-4c25-8d9b-0bd651e249c7" />
<img width="990" height="642" alt="image" src="https://github.com/user-attachments/assets/2887978d-1882-4e39-9c7e-1b61af599348" />
<img width="1156" height="547" alt="image" src="https://github.com/user-attachments/assets/15fbcda2-e0db-4c25-9f3e-5654efc20ce1" />
3. now login to the oracle user and go to the sqlplus and see the contril file location. and down the database
                                  SQL>SHUT INNIDEATE;
<img width="1082" height="772" alt="image" src="https://github.com/user-attachments/assets/10e58bd3-6280-4412-88f5-2cdab1a8d662" />
4. now login to your grid user set your enviorement the type asmcmd > ls > you can see the SATA,DATA1 & FRA is showing
   > cd DATA > ls > cd prod > ls   now you should see the controlfile location
   <img width="415" height="712" alt="image" src="https://github.com/user-attachments/assets/fe879299-a4da-459f-a24b-6f99ee997a18" />
5. now copy the controlfile01.ctl to +DATA1 so command is - cp control01.ctl +DATA1/
                     (ASMCMD ACCEPTS ONYONE SOURCE AND ONE TARGET)
      now go to the data1 and see is contrilfile came or not you cann see it is there
         now go back to sqlplus 
<img width="930" height="662" alt="image" src="https://github.com/user-attachments/assets/d1ad03a7-fc23-4386-a29d-7750f8e36c7c" />
6. now shut down your database > and do startup nomount > then 
alter system set control_files='+DATA/PROD/control01.ctl','+FRA/PROD/control02.ctl','+DATA1/control03.ctl'scope=spfile;
   then shut down the database > and startup the database.  now check the contrilfile.
<img width="1896" height="826" alt="image" src="https://github.com/user-attachments/assets/58ea336f-3bbc-45f0-9ca5-40fbf7506594" />
<img width="1117" height="302" alt="image" src="https://github.com/user-attachments/assets/d6447181-823a-4f4c-884c-ec7e1fe77caf" />

