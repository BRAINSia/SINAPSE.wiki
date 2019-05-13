helpful paths:   
abpwrs@caudate:/localscratch/Users/johnsonhj/20181002_LesionMappingBAW/UIOWA2018_LesionMapping/nifti_net_125_full_labelmap_config/exp05_96x96x96_2b_0.05lr          


Path to data:
/Shared/sinapse/tmp_phd_data


NiftyNet command:
``` bash
cd /NiftyNet/
python net_run.py -a niftynet.contrib.landmark_application.landmark_application.LandmarkApplication -c /path/to/config.ini
```

### NiftyNet files to add/modify
This is the custom config file we will want to use to run landmark detection
```text
/PATH/TO/SINAPSE/20190329_FiducialFinder/networks/test_landmark_1/test_landmark_1_config.ini
```
This is the LandmarkApplication class that will run our landmark detection networks.      
NOTE: this is **BRAINSia/NiftyNet** not NifTk/NiftyNet
```text
/PATH/TO/NiftyNet/niftynet/contrib/landmark_application/landmark_application.py
```
This file & directory needs to be created. This will read in our fcsv files and create the Tensorflow Tensor that represents the 1D vector output.
```text
/PATH/TO/NiftyNet/niftynet/contrib/fcsv_loader/fcsv_loader.py
/PATH/TO/NiftyNet/niftynet/contrib/fcsv_loader/__init__.py
```
