## pydeface, mri_deface, quickshear, mridefacer

Clone https://github.com/ArjitJ/BIDSonym

In the BIDSonym directory, Build.   
`docker build -t abc .`

Generate files.txt, containing the path of the images as they would be in the docker container. For Example,  
foo.py
```
import glob
path = '/Shared/sinapse/20190521_LandmarkIdentification/PHDBIDS/' #YOUR MAIN DIR PATH HERE
import os
files = [f for f in glob.glob(path + "**/*T1w.nii.gz", recursive=True)] #This gets all imgs with T1w.nii.gz at the end, modify this for T2, PDT2 etc
for i in files:
    print('/zzz'+i) #Instead of zzz, use your docker mount dir
```

python3 foo.py > files.txt

Run docker in parallel

`parallel --jobs 9 'docker run -i -v /:/zzz abc:latest {1}' :::: files.txt `

Here replace zz with your mount dir 

## NRG Face Masking

Save this code somewhere as nrg_deface.py

```
import os
import subprocess
import sys
fullinputpath = sys.argv[1] 
inputwoext = fullinputpath[:-7]
outputwoext = inputwoext + '_nrg'
if not os.path.exists(outputwoext+'.nii.gz'):
    dirname = os.path.dirname(outputwoext)
    basename = os.path.basename(outputwoext)
    os.chdir(dirname)
    subprocess.call(["fslchfiletype", "ANALYZE", fullinputpath, outputwoext])
    subprocess.call(["mask_face_nomatlab", outputwoext, "-a"])
    subprocess.call(["fslchfiletype", "NIFTI_GZ", dirname + '/maskface/' + basename+'_full_normfilter'])
    subprocess.call(["fslchfiletype", "NIFTI_GZ", dirname + '/maskface/' + basename+'_mask'])
    subprocess.call(["fslchfiletype", "NIFTI_GZ", dirname +'/maskface/' + basename+'_obj_mask'])
    subprocess.call(["fslchfiletype", "NIFTI_GZ", dirname +'/maskface/' + 'MNI152_on_'+basename])
    subprocess.call(["fslchfiletype", "NIFTI_GZ", outputwoext])
```

Pull https://cloud.docker.com/repository/docker/arjitj/face-mask and Run

Go to the directory you saved nrg_deface.py in and run in parallel (This is inside the docker container)

`parallel --jobs 9 'python nrg_deface.py' :::: files.txt`




