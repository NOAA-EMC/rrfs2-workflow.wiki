### 1. FIX_RRFS2 at AWS
The FIX_RRFS2 dataset is released and publicly available at the following AWS S3 location:    
https://noaa-gsl-experimental-pds.s3.amazonaws.com/index.html#fix_rrfs2/

For example, the `fix_rrfs2/v2.1.4-3.4` release consists of two main components:
- main/: approximately 126 GB
- bumploc/: approximately 54 GB

Together, these directories contain the fix files required by various components of the RRFSv2 workflow, including:
- Fengsha dust input files
- RAVE dummy input files
- CRTM coefficient files
- Precomputed localization files
- Precomputed MPAS graph partition files
- GSI background-error binary files
- MPAS mesh grid, static, invariant files
- MPAS model TBL/DBL files
- Initial satellite bias (satbias) files
- Lake and land masks
- UPP lookup tables and control files
- Other supporting fix files required by the RRFSv2 workflow

> **NOTE1**: As described in Section 3, small text files are included directly in the rrfs2-workflow repository rather than in FIX_RRFS2.    
> **NOTE2**: FIX_RRFS2 is pre-staged on `Ursa`, `Hera`, `Gaea`, `Orion`, `Hercules`, `Derecho (partially)` and no need to download it from AWS.

### 2. Download FIX_RRFS2 and link it in rrfs2-workflow
#### 2.1 Make sure `awscli` is available
If `awscli` is not available, users can follow [this user guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) to install it.

For example, AWS CLI v2 can be installed in a user's home directory on an HPC system as follows:
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
./aws/install -i $HOME/aws-cli  -b $HOME/bin
```
#### 2.2. Download FIX_RRFS2
```
mkdir FIX_RRFS2
cd FIX_RRFS2
aws s3 sync s3://noaa-gsl-experimental-pds/fix_rrfs2/v2.1.4-3.4/main  ./   --no-sign-request
```
Users may need to generate their own bump localization files for 3DEnVar or hybrid 3DEnVar based on the MPI layout appropriate to their HPC environment. See [this wiki page](https://github.com/NOAA-EMC/rrfs2-workflow/wiki/Generate-static.nc,-invariant.nc-and-bumploc.nc) for instructions on generating BUMP localization files..

Some precomputed bump localization files (conus3km: 400, 800 cores; conus12km: 40, 80, 120 cores; na12km: 400 cores) are available on AWS.     If one of these configurations is appropriate for your environment, download the precomputed files with:
```
cd FIX_RRFS2
aws s3 sync s3://noaa-gsl-experimental-pds/fix_rrfs2/v2.1.4-3.4/bumploc  ./bumploc   --no-sign-request
```
#### 2.3 Link FIX_RRFS2 in rrfs2-workflow
Some files in `FIX_RRFS2` have multiple versions. Selection of the appropriate files is handled automatically by rrfs2-workflow through its GIT version history.    
Each rrfs2-workflow commit is associated with a version number, such as `v2.1.4-4.5`.     
FIX_RRFS2 releases on AWS are similarly versioned, such as `v2.1.4-3.4`.     
A FIX_RRFS2 release is compatible with rrfs2-workflow versions starting from the corresponding version up to, but not including, the next FIX_RRFS2 release. For example, if two consecutive FIX_RRFS2 releases are: `FIX_RRFS2/v2.1.4-3.4`, `FIX_RRFS2/v2.1.4-9.9`, then `FIX_RRFS2/v2.1.4-3.4` is used by rrfs2-workflow versions from `v2.1.4-3.4` through `v2.1.4-9.8`.    
>**NOTE**: `v2.1.4-9.9` is used here only as an example to illustrate the versioning scheme; it does not imply that this exact version will be released.

Because rrfs2-workflow manages the selection and linking of fix files, **do not copy the contents of FIX_RRFS2 directly into** `rrfs2-workflow/fix/`. Instead, configure rrfs2-workflow to point to the downloaded FIX_RRFS2 directory.    

The recommended method is to configure `FIX_RRFS_LOCATION` in `workflow/tools/init.sh`:
```
cd rrfs2-workflow/workflow
vi tools/init.sh
   # under the hostgeneric entry, replace "exit 0" with "FIX_RRFS_LOCATION=/path/to/FIX_RRFS2"
export MACHINE=hostgeneric
   # now, build.sh, setup_rocoto.py will link correct fix files automatically
```
Alternatively, you can create the `.agent` symbolic link directly:
```
cd rrfs2-workflow/fix
ln -snf /path/to/FIX_RRFS2 .agent
```
The first method is recommended because it provides a persistent configuration that can be recreated automatically by the workflow tools. The second method is convenient for temporary or manual setups, but the `.agen`t symbolic link may be overwritten when `build.sh` or `setup_rocoto.py` is run.

### 3. Under the hood

To run the end-to-end MPAS- and JEDI-based RRFS workflow (v2), in addition to cloning the code repository, users need to stage a set of **fix files**, which are an integral part of the experimental RRFSv2 system.

Fix files are files that do not change from one workflow cycle to another. They include both text and binary files.

For small text files (usually less than 1MB), we track them in the rrfs2-workflow repository directly, just like source codes, scripts, configuration files, etc. Therefore, users automatically obtain these files when they clone the rrfs2-workflow repository.

Binary files and large text files, however, are not tracked directly in the rrfs2-workflow repository in order to avoid making the repository unnecessarily large. The binary fix files used by RRFSv2 have accumulated to several hundred gigabytes and cannot be efficiently tracked or diffed incrementally by Git. Even a one-byte change to a binary file would require Git to store another complete copy of that file.

To address this issue, binary files and large text files are maintained in a centralized location on each supported HPC platform and linked to the appropriate locations within the rrfs2-workflow repository (under the `fix/` directory). This approach allows us to maintain only one copy of the large fix files on each HPC system while enabling many users to access them seamlessly and transparently.

Although these files remain "fixed" between workflow cycles, they still evolve gradually throughout the Research-to-Operations (R2O) development process. To adhere as closely as possible to the fundamental Git philosophy of tracking and reproducing changes, we track changes to the fix-file links within the rrfs2-workflow repository. In addition, a dedicated FIX_RRFS2 management team maintains the corresponding binary files using the [`git-mega`](https://github.com/git-mega/git-mega) package based on SHA512 hashes. More details about this process can be found at [this wiki page](https://github.com/NOAA-EMC/rrfs2-workflow/wiki/fix-file-management-policy).

