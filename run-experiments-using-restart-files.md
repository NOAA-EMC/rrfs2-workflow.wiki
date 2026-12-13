### 1. run `workflow/ush/mpasout_to_restart.py`
This will replace all `mpasout` occurrences in the rrfs2-workflow scripts/namelists to `restart`

### 2. Add `export RESTART_INTERVAL=1` in the exp setup files