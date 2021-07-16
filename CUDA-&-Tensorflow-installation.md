Check all the requirements
https://www.tensorflow.org/install/source

For the most part I followed
https://towardsdatascience.com/setting-up-tensorflow-gpu-with-cuda-and-anaconda-onwindows-2ee9c39b5c44
But, I installed tensorflow-gpu using the conda install command

**CUDA 10.1**
'conda install -c anaconda cudatoolkit' will give you the latest version (11.0 as of 210716) but, conda only support tensorflow 2.3 at the moment So you can see the toolkit you need here https://www.tensorflow.org/install/source
For tensorflow 2.3 it's 10.1
So you do
`conda install -c anaconda cudatoolkit=10.1`

**Tensorflow 2.3**
Conda will do this by itself

**Pyhton 3.8**
See the towardsdatascience article

cuDNN
conda install -c anaconda cudnn


Because of tensorflow 2.3 we can't use 3.9 yet
https://www.tensorflow.org/install/pip