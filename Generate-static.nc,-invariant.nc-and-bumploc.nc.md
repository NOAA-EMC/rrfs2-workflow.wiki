invariant.nc will be different for different INPUT source models (GFS, GEFS, RAP, etc).

# 1. clone and build rrfs2-workflow
# 2. get the grid.nc and graph.info files
There are different methods to generate target `grid.nc` and `graph.info` files.    
This page assumes they are already available, for example `ar3.5km.grid.nc` and `ar3.5km.graph.info`.    
<br>
Copy the files to `rrfs2-workflow/fix` as follows:
```
cp ar3.5km.grid.nc to fix/ar3.5km
cp ar3.5km.graph.info to fix/graphinfo
```
Follow [this wiki page](https://github.com/NOAA-EMC/rrfs2-workflow/wiki/generate-new-partition-graphinfo-files) to generate needed graphinfo partition files to be used in the subsequent steps.

# 3. Set up an rrfs2-workflow experiment for generating `static.nc` and `ugwp_oro_data.nc`
### 3.1. start from a template exp file, such as exp/exp.conus12km
Set `MESH_NAME`, `COLDSTART_CYCS_DO_DA=true` (if generating bumploc.nc) and other variables as needed. 
Then run `setup_rocoto.py` to set up an experiment

### 3.2. Prepare for the `ic` task
Run the corresponding `ungrib_ic` task first, e.g. `rboot 202405060000 ungrib_c`.

After the successful completion of `ungrib_ic`, run the following commands to update `namelist.init_atmosphere`, `streams.init_atmosphere` and `exrrfs_ic.sh`
```
workflow/tools/prep_for_mesh_fixes/static.sh <hrrrv5|mpas_global>
   # mesoscale_reference or convection_permitting may work, but not tested
```
Note: if doing global, need to ensure `config_blend_bdy_terrain = fase` in `namelist.init_atmosphere`.

### 3.3. go to expdir and run the first cycle up to completion of the `ic` task
One may change `cyclethrottle="1"` in rrfs.xml but this is not a must.
```
bkg_rrun 202405060000
```

### 3.4. copy `static.nc` and `ugwp_oro_data.nc` out of the IC task run directory to `fix/meshes`
Eg:
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/PR2rrfs2-workflow/ea5km/stmp/20240506/rrfs_ic_00_v2.1.2/det/ic_00
cp static.nc $HOMErrfs/fix/ar3.5km/ar3.5km.static.nc
cp ugwp_oro_data.nc $HOMErrfs/fix/ar3.5km/ar3.5km.ugwp_oro_data.nc
```
Note: (1).need to add the associated mesh name (e.g. `ar3.5km`)    
(2) `static.sh` makes some temporary changes under parm/. Users need to revert those temporary changes in order to run regular workflow correctly.

# 4. Generate `invariant.nc`
#### 4.1. Prepare for the `ic` task
```
workflow/tools/prep_for_mesh_fixes/invariant.sh <hrrrv5|mpas_global>
   # mesoscale_reference or convection_permitting may work, but not tested
```
Note: if doing global, need to ensure `config_blend_bdy_terrain = fase` in `namelist.init_atmosphere`.

### 4.2. go to expdir and rewind/reboot the `ic` task
```
rwind 202405060000 ic
rboot 202405060000 ic
```

### 4.3. copy `invariant.nc` out of the IC task run directory to `fix/meshes`
Eg:
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/PR2rrfs2-workflow/ea5km/stmp/20240506/rrfs_ic_00_v2.1.2/det/ic_00
cp invariant.nc $HOMErrfs/fix/ar3.5km/ar3.5km.invariant.nc_L60_GFS
```
NOTE: (1). need to add the associated mesh name, vertical level (eg. `L60`) and external model (eg, `GFS`, `GEFS`, etc).    
(2). To generate GEFS-based invariant.nc files, one can set `IC_EXTRN_MDL_NAME="GEFS"`, change `gep#gmem#` to `gep01` in the exp file and then run the deterministic `ungrib_ic` and `ic` tasks.    
(3). `invariant.sh` makes some temporary changes under parm/. Users need to revert those temporary changes in order to run regular workflow correctly.

# 5. Generate new bumploc NICAS files
### 5.1. Restore `parm/` changes made in previous steps
```
cd rrfs2-workflow
git checkout parm scripts
```
### 5.2. Prepare for the `jedivar` task
```
workflow/tools/prep_for_mesh_fixes/bumploc.sh
```

### 5.2. go to expdir, rewind the `ic` task and run the workflow normally up to the first jedivar task
Be sure that `COLDSTART_CYCS_DO_DA` is `true` in rrfs.xml
```
rwind 202405060000 ic
bkg_rrun 202405060000
```
### 5.3. Copy bumploc files out of the JEDIVAR task run directory to `fix/bumploc`
Eg.
```
cd /gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/PR2rrfs2-workflow/test3p5km/stmp/20240506/rrfs_jedivar_00_v2.1.2/det/jedivar_00
mkdir ar3.5km_L60_800_401km11levels
mv bumploc*.nc ar3.5km_L60_800_401km11levels/
mv ar3.5km_L60_800_401km11levels $HOMErrfs/fix/ar3.5km/bumploc
```

Note: `bumploc.sh` makes temporary changes to `exrrfs_jedivar.sh` and one needs to revert those temporary changes in order to run regular workflow correctly. 