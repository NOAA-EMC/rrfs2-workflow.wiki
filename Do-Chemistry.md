Most steps follow the same instructions as regular rrfs2-workflow with some special options or configurations at some steps.    

# 1. Build
```
which git-lfs 2>/dev/null ||  module load git-lfs
GIT_LFS_SKIP_SMUDGE=1 git clone -b rrfs-mpas-jedi --recursive https://github.com/NOAA-EMC/rrfs2-workflow
cd rrfs2-workflow/sorc
./build.all noda
```
**NOTE**:  
- If doing chemistry data assimilation, one needs to remove the `no_da` option and build as `./build.all`
- If one want to do more chemistry species beyond smoke/dust, one needs to add the `chem` option and build as `./build.all chem noda`, which will clone the `cheMPAS-Fire/MPAS-Model` to replace the default MPAS-Model
- To allow chemistry applications use a MPAS-Model version between the official workflow one (more stable) and the cheMPAS-Fire one (0Day changes), one may replace "chem" in the above entry with "chemrrfs".

# 2. Setup and run experiments:
Example:
```
cd workflow
cp exp/exp.conus12km exp.conus12km
cp config_resources/config.chemistry .
vi exp.conus12km # set DO_CHEMISTRY=true; modify EXP_NAME, OPSROOT, RETRO_PERIOD and others as needed.
vi config.chemistry # double check whether chemistry related variables are set correctly
./setup_rocoto.py exp.conus12km
``` 
**NOTE**:  
1. To run experiments without data assimilation, one will need to turn off DA in the exp file by modifying a few parameters.    
To facilitate this process, one can run such as `tools/chem_coldstart_exp_tweak.py exp.conus12km` to make needed changes in one command.

2. For simplicity or easier to reuse, one can combine `exp.conus12km` and `config.chemistry` into one file (such as [exp.dev2](https://github.com/wx-workflow/exp_depot/blob/main/dev2/exp.dev2_ursa)) and use this file directly without `config.chemistry`. In this situation, be sure to remove `config.chemistry` from the current directory otherwise it may unexpectedly overwrite some settings in exp.dev2.

The other procedures/steps are the same as running regular RRFS experiments in this documentation [link](https://github.com/NOAA-EMC/rrfs2-workflow/blob/rrfs-mpas-jedi/doc/build_and_run.md)

# 3. Under the hood
### 3.1 The RAVE_dummy file
One can create a new dummy file from an RAVE emission file under the `prep_chem` run directory using the utility `workflow/tools/chem_create_rave_dummy.sh`.    
    
Usually, one mesh only needs one corresponding RAVE_dummy file. Once created, users need to copy it to under `fix/chemistry/RAVE` for local use temporarily and then request the FIX_RRFS2 management team to stage and sync it to all supported platforms.

### 3.2 Specify chemistry emission groups
One can set what groups to be included in the workflow by configuring the `CHME_GROUPS` variable in `config.chemistry` or an exp file:    
Examples:
```
CHEM_GROUPS="smoke" 
CHEM_GROUPS="smoke, dust"
CHEM_GROUPS="smoke, anthro, pollen, dust, rwc"
```
### 3.3 Staged chemistry input data
```
Hera/Ursa: /scratch4/BMC/acomp/cheMPAS-Fire/input
   and realtime raw RAVE data: /public/data/grids/nesdis/3km_fire_emissions
Gaea: /gpfs/f6/drsa-fire3/world-shared/cheMPAS-Fire/input
```

### 3.4 Cycling chemistry species from restart files during cold start cycles
After the merge of PR https://github.com/NOAA-EMC/rrfs2-workflow/pull/1748/, all aerosol tracers are cycled during cold start hours from restart files in prep_ic task. In order to run the first cold start, one has to take one of the two options below: 

Option 1: Stage restart files. Note that fire emission process look back 24 hours (EBB 2, not available yet; current EBB 1 take smoke emissions directly from RAVE) to generate new emission data, if you want to restart several test experiments from the same start state, please link or copy one full day of control run. More details coming soon after the merge. 

Option 2: After the completion of first cycle ic task(s), force boot the first prep_ic from all aerosol fields from IC source, which can be all 0 if no tracers available in the IC source used. 
```
rboot YYYYMMDDHHMM prep_ic
or
rocotoboot -w rrfs.xml -d rrfs.db -c 202405120000  -t prep_ic
```