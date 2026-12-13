Generally, we are expected to set `KEEPDATA=NO` when running rrfsv2 experiments so as to purge temporary `DATA` in time to save lots of disk space.

But one may want to keep `DATA` for a specific task in the debugging process. For example, we may want to keep all JEDIVAR task run directories for further examination.

PR https://github.com/NOAA-EMC/rrfs2-workflow/pull/1013 introduced this capability.

Each task can define its own `KEEPDATA` value.
One can set `KEEPDATA[_TASKID]` variables as needed in the exp setup files.

A few setting examples:
1. If one does NOT need to keep any `DATA` directories, set as follows:
```
KEEPDATA=NO
``` 
&emsp;This is the default setting.    

2. If one wants to keep all `DATA` directories, set as follows:
```
KEEPDATA=YES
``` 
&emsp;This will consume lots of disk space and hence not recommended.

3. If one wants to purge the `DATA` directories for all tasks except the `jedivar` and `ic` tasks , set as follows:
```
KEEPDATA=NO
KEEPDATA_JEDIVAR=YES
KEEPDATA_IC=YES
```
4. If one want to keep all `DATA` directories except the `MPASSIT` and `UPP` tasks, set as follows:
```
KEEPDATA=YES
KEEPDATA_MPASSIT=NO
KEEPDATA_UPP=NO
```
