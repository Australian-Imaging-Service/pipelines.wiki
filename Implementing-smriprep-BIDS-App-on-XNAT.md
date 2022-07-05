**(Error):** 

The **jq** code failed since it could not find the SliceTiming field.

**(Fix):** 

The json file could be found in the Pydra workflow cache directory by typing this in the terminal:

_**find ~/.xnat4tests/xnat_root/build -name '*.json'**_

and then checking the XNAT CS UI dialog to find the name of the sub-dir used for the run we were looking at (go to the related XNAT session, then press download in the history section to see the sub-dir name).
 
In our case, the SliceTiming field was modified by doing this in the terminal:

_**jq ".SliceTiming[] /= 1000.0" ./`sub-dir-name`/bids-dataset/sub-DEFAULT/func/sub-DEFAULT_task-rest_bold.json**_
