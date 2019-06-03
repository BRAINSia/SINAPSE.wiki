<!--Created a new venv for the project, virtualenv tpmedrl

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

## Follow This-->

Created a new venv for trying out the previous version of tensorpack(0.8.0)[[https://github.com/amiralansary/tensorpack-medical/issues/9#issuecomment-493283146]]. Download tensorpack 0.8.0 from [[https://github.com/tensorpack/tensorpack/releases/tag/0.8.0]]. Change setup.cfg to this [[https://github.com/tensorpack/tensorpack/blob/2aefaf781d31a374bcdeafbc36f2e284a38f2286/setup.cfg]]. install tensorpack using python3 setup.py install. Install the rest of the things as done above. Run python3 DQN.py --task eval --algo DQN --gpu 0 --load data/models/DQN_multiscale_brain_mri_point_pc_ROI_45_45_45/model-600000 --files './data/filenames/image_files.txt' './data/filenames/landmark_files.txt'. 

Traceback (most recent call last):
  File "DQN.py", line 235, in <module>
    output_names=['Qvalue']))
  File "/home/arjjain/Prev Version/prev/lib/python3.6/site-packages/tensorpack-0.8.0-py3.6.egg/tensorpack/predict/base.py", line 163, in __init__
    config.tower_func(*input.get_input_tensors())
  File "/home/arjjain/Prev Version/prev/lib/python3.6/site-packages/tensorpack-0.8.0-py3.6.egg/tensorpack/tfutils/tower.py", line 199, in __call__
    output = self._tower_fn(*args)
  File "/home/arjjain/Prev Version/prev/lib/python3.6/site-packages/tensorpack-0.8.0-py3.6.egg/tensorpack/graph_builder/model_desc.py", line 122, in build_graph
    self._build_graph(inputs)
  File "/home/arjjain/Downloads/tensorpack-0.8.0/tensorpack-medical/examples/LandmarkDetection/DQN/DQNModel.py", line 151, in _build_graph
    self.predict_value = self.get_DQN_prediction(state)
  File "/home/arjjain/Prev Version/prev/lib/python3.6/site-packages/tensorpack-0.8.0-py3.6.egg/tensorpack/tfutils/scope_utils.py", line 46, in wrapper
    return func(*args, **kwargs)
  File "/home/arjjain/Downloads/tensorpack-0.8.0/tensorpack-medical/examples/LandmarkDetection/DQN/DQNModel.py", line 145, in get_DQN_prediction
    return self._get_DQN_prediction(image)
  File "DQN.py", line 88, in _get_DQN_prediction
    with argscope(Conv3D, nl=PReLU.symbolic_function, use_bias=True):
  File "/usr/lib/python3.6/contextlib.py", line 81, in __enter__
    return next(self.gen)
  File "/home/arjjain/Prev Version/prev/lib/python3.6/site-packages/tensorpack-0.8.0-py3.6.egg/tensorpack/tfutils/argscope.py", line 45, in argscope
    _check_args_exist(l.symbolic_function)
  File "/home/arjjain/Prev Version/prev/lib/python3.6/site-packages/tensorpack-0.8.0-py3.6.egg/tensorpack/tfutils/argscope.py", line 41, in _check_args_exist
    assert k in args, "No argument {} in {}".format(k, l.__name__)
AssertionError: No argument nl in Conv3D

Go to YOUR_ENV/lib/python3.6/site-packages/tensorpack_medical/models/conv3d.py and comment out the first definition of Conv3D and uncomment the second definition. Working Fine

Create a new venv for testing multiagent. 
Go to data/filenames, and for both the files, just keep the first line (Only 1 example)
Change files_list[X] to files_list[X].name in filesListBrainMRLandmark __init__ (dataReader.py)
replace filesListFetalUSLandmark with filesListBrainMRLandmark in medicalplayer __init__ (medical.py)
For all the Fully Connected blocks in DQN.py, replace activation with nl
Make the steps per epoch to be 1000 for now
make it all_landmarks[i] on line 285 dataReader.py 
These steps make the training work. i.e we could run the command python3 DQN.py --task train --algo DQN --gpu 0 --agents 2 --files './data/filenames/image_files.txt' './data/filenames/landmark_files.txt' 
Interrupt it after 1 epoch

python3 DQN.py --task train --algo DQN --gpu 0 --agents 2 --files './data/filenames/image_files.txt' './data/filenames/landmark_files.txt' also works fine. Interrupt it.

Modify task = args.task on line 272 DQN.py

replace target_point = self._target_loc[i] by
 target_point = None
 if self.task != 'play':
     target_point = self._target_loc[i]
 on line 734 medical.py

python3 DQN.py --task play --algo DQN --gpu 0 --agents 2  --load ./train_log/dev/model-1000 --files './data/filenames
/image_files.txt' also works

In medical.py

gifname = self.filename[0] + '.gif' on line 810
remove i=1 in line 731
Line 766, 'Agent ' to be replaced with 'Agent ' + str(i)

Till now

Single Agent works fine

Multi Agent works but the inferences show the agents going away from the target. Need to train more to confirm.

Multi agent changes contd

in medical.py, on line 249, make it filepath[0], and, insert the line self._image, self._target_loc, self.filepath, self.spacing = next(self.sampled_files) just below it.
add self._images = None on line 174, self._images = [] on line 248, create variable lists, self.spacings, self._target_locs, self._images to store these just like filepath is being stored



Things to do

Check whats wrong with the 250 imgs mri_deface.

Change header of fiducial files

Try different types of heuristics for the model. Coarse to Fine. 5lmks -> 15 lmks -> ... (initializer and/or params in net) and optimize these too

Try out other variants, DDQN etc

Fix up the mean location and input due to irregularity in landmark files. Account for missing landmarks DONE

Check on a position sensitive(x and z different) fiducial to see if we need to transform landmarks from x,y,z to z,y,x DONE

Check if it works on Data Tranforms like rotation.

Get the actual coordinates of the predicted fiducials DONE. 

Read the paper (Brain Constellation) DONE

Try defacing on the network 

write scripts for automating preprocess input DONE

write scripts for easy installation  [[https://drive.google.com/open?id=1Z7v9WAZnzMWnQytlFd9_NOlQZoXNWSa4]]

make a poster

tensorboard DONE

use all this to get the landmarks AC LE RE PC automatically DONE