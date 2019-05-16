Created a new venv for the project, virtualenv tpmedrl

source tpmedrl/bin/activate

Install tensorpack from git, pip3 install --upgrade git+https://github.com/tensorpack/tensorpack.git

Install tensorpack-medical from git, pip3 install -U git+https://github.com/amiralansary/tensorpack-medical.git

clone tensorpack-medical repo, git clone https://github.com/amiralansary/tensorpack-medical.git

cd tensorpack-medical/examples/LandmarkDetection/DQN/

Install dependencies, pip3 install tensorflow tensorflow-gpu opencv-python pillow gym IPython SimpleITK

python3 DQN.py --task eval --algo DQN --gpu 0 --load data/models/DQN_multiscale_brain_mri_point_pc_ROI_45_45_45/model-600000 --files './data/filenames/image_files.txt' './data/filenames/landmark_files.txt'

Traceback (most recent call last):
  File "DQN.py", line 23, in <module>
    from tensorpack_medical.models.conv3d import Conv3D
  File "/home/arjjain/tpmedrl/lib/python3.6/site-packages/tensorpack_medical/models/conv3d.py", line 9, in <module>
    from tensorpack.tfutils.common import get_tf_version_number
ImportError: cannot import name 'get_tf_version_number'
