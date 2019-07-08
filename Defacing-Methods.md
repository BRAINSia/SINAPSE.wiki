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

`parallel --jobs 9 'docker run -i -v /:/zzz abc:latest --filename {1}' :::: files.txt `

Here replace zz with your mount dir 

## NRG Face Masking

Presentation : [nrg-facemasking.pdf](https://drive.google.com/file/d/1CQYp-r07lJWfFgiBu_Cl0Zm3O_HThVZz/view?usp=sharing)

Source [nrg-facemasking.py](https://gist.github.com/ArjitJ/b206c1791130fc3cfb16a52a5af13430)

Pull https://hub.docker.com/r/arjitj/nrg-face-mask and Run

Go to the directory you created files.txt and run in parallel (This is inside the docker container)

`parallel --jobs 9 'nrg-facemasking --inputpath {1}' :::: files.txt`




