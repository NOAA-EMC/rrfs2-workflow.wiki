Currently, the UFS_MPAS rrfs2-workflow only supports coldstart-only experiments.    
The DA cycling are under active development and will be available in 1\~2 month or so.     
The ensemble capability will be available for testing in 3\~6 months.   
Tested on gaeac6, gaeac7, and ursa with Intel oneAPI under spack-stack-2.1.1.

All procedures are the same as the standalone_MPAS rrfs2-workflow described in [this wiki page](https://github.com/NOAA-EMC/rrfs2-workflow/blob/rrfs-mpas-jedi/doc/build_and_run.md), except the following build and exp setup steps: 

## 1. build rrfs2-workflow with UFS_MPAS
Add `ufs` as an command line option to `build.all`, for example `build.all noda ufs` or `build.all ufs`    
build.all will download ufs-weather-model on the fly if it does not exist under sorc/.    

If users want to re-download ufs-weather-model, they need to rename/remove the existing ufs-weather-model/.

If users want to user a different version of ufs-weather-model, they can rename/remove the existing ufs-weather-model and just git clone target version directly.    


## 2. Setup rrfs2-workflow with UFS_MPAS
UFS_MPAS shares the same workflow interfaces and procedures with the standalone MPAS.    
User can reuse any existing exp setup files.    
Adding `export DO_UFS=true` to an exp setup file and `setup_rocoto.py` will set up a UFS_MPAS-enabled rrfs2 workflow.    

Here is an example to run conus12km coldstart-only experiments:
```
cd rrfs2-workflow/workflow
tools/coldstartonly.py exp/exp.conus12km
vi exp.conus12km_coldstartonly
   # change or add "export DO_UFS=true"  
   # set up forecast length, eg. for i in {0..23..12}; do arr[$i]="12"; done
   # modify others as needed; usually need to change OPSROOT, ACCOUNT, QUEUE, PARTITION

source tools/load_pyDAmonitor.sh
./setup_rocoto.py exp.conus12km_coldstartonly
```
Here is a reference exp setup file: [exp.conus12km_ufs_coldstartonly](https://github.com/wx-workflow/exp_depot/blob/main/coldstart_only/exp.conus12km_ufs_coldstartonly), which ran successfully on gaeac6, gaeac7, and ursa
