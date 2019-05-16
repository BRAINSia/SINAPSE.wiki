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

Change get_tf_version_number to get_tf_version_tuple in models/conv3d.py and models/tflayer.py(in the cloned repo as well as in site-packages), (This change converts, for instance, 1.4 to (1, 4))

python3 DQN.py --task eval --algo DQN --gpu 0 --load data/models/DQN_multiscale_brain_mri_point_pc_ROI_45_45_45/model-600000 --files './data/filenames/image_files.txt' './data/filenames/landmark_files.txt'

WARNING: The TensorFlow contrib module will not be included in TensorFlow 2.0.
For more information, please see:
  * https://github.com/tensorflow/community/blob/master/rfcs/20180907-contrib-sunset.md
  * https://github.com/tensorflow/addons
If you depend on functionality not listed there, please file an issue.

Traceback (most recent call last):
  File "DQN.py", line 235, in <module>
    output_names=['Qvalue']))
  File "/home/arjjain/tpmedrl/lib/python3.6/site-packages/tensorpack/predict/config.py", line 86, in __init__
    self.input_signature = model.get_input_signature()
  File "/home/arjjain/tpmedrl/lib/python3.6/site-packages/tensorpack/utils/argtools.py", line 200, in wrapper
    value = func(*args, **kwargs)
  File "/home/arjjain/tpmedrl/lib/python3.6/site-packages/tensorpack/graph_builder/model_desc.py", line 86, in get_input_signature
    inputs = self.inputs()
  File "/home/arjjain/tpmedrl/lib/python3.6/site-packages/tensorpack/graph_builder/model_desc.py", line 116, in inputs
    raise NotImplementedError()
NotImplementedError

Tried cloning the tensorpack repo since that also has a DQN example code. Didn't work(error1.log).
