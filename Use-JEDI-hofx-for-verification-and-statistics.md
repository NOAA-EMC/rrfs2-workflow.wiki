Users can turn on `export DO_HOFX=true` in an exp file so as to generate the hofx task for each cycle, which will compute OMF (or OMB, Observation Minus Forecast or Observation Minus Background) pairs at different forecast hours for downstream processing such as verification, monitoring, etc.

## 1. The following two parameters can be used to customize the hofx tasks:

`export HOFX_FHRS="000 001 012"`: set the forecast hours to compute hofx against.     

`export IODA_PATH=/path/to/existing/ioda/observation/files`: this is an optional setting.     
- If not set, rrfs2-workflow will find corresponding ioda observation files from the current experiment `COMOUT` directory (i.e. `{COMROOT}/{NET}/{rrfs_ver}/{RUN}.{PDY}/{cyc}/ioda_bufr/{WGF}`).    
- If set, rrfs2-workflow will find corresponding ioda observation files from `{IODA_PATH}/{RUN}.{PDY}/{cyc}/ioda_bufr/{WGF}`

## 2. Prepare ioda observation files in advance
The hofx task will need "future" ioda observations files. For example, if we want to compute hofx for 12h forecast initialized at 20240506_00z, we will need ioda observation files at 20240506_12z.

There are two ways to prepare ioda observations files in advance.
#### 2.1 Run the `ioda_bufr` tasks for all retro cycles first and then link them to current experiment `COMOUT`.
Refer to slide 19 of [rrfs2-workflow in-depth](https://docs.google.com/presentation/d/1HPx2LzX8Hf9Imztl4OpyXdyTTWoN4hBOId4AP7bhyYM/edit?slide=id.g357554e7044_0_7#slide=id.g357554e7044_0_7) on how to run selected tasks in the workflow

#### 2.2 Reboot all `ioda_bufr` tasks first in the current experiment
e.g.
```
yes | rboot 202405060000:202405140000 ioda_bufr
```


**NOTE**: The hofx task does not support realtime runs at the moment (except for f000) since we cannot access future observations in realtime. In the future, if we can save the mpasout.nc forecast files from real-time runs, we may run hofx in a delayed fashion.