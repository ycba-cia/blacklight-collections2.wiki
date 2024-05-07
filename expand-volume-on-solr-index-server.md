On spinup the problem (can't even log in):.  
-rw-rw-r-- 1 ermadmix ermadmix   108270575 May  4 14:00 cc2_2024-05-04.log.  
-rw-rw-r-- 1 ermadmix ermadmix 16640065536 May  7 14:06 cc2_2024-05-07.log.  
Error from server at http://10.5.96.78:8983/solr/ycba_blacklight: java.io.IOException: No space left on device.  
Caused by: java.lang.OutOfMemoryError: unable to create new native thread. 

go to spinup.internal.yale.edu and (1) stop (takes a long time) (2)start, (3) now ssh into spinup.  
  
on solr 10.5.96.78 follow direction for AWS, and do growpart and resize once AWS optimizing.  
https://stackoverflow.com/questions/11014584/ec2-cant-resize-volume-after-increasing-size. 
sudo lsblk.  
nvme0n1     259:0    0   150G  0 disk. 
└─nvme0n1p1 259:1    0    75G  0 part /. 

sudo growpart /dev/nvme0n1 1. 
CHANGED: partition=1 start=2048 old: size=157284319 end=157286367 new: size=314570719,end=314572767

sudo resize2fs /dev/nvme0n1p1

