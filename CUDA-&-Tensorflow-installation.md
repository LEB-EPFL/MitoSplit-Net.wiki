Check all the requirements: https://www.tensorflow.org/install/source

Follow the steps in this blog: https://towardsdatascience.com/setting-up-tensorflow-gpu-with-cuda-and-anaconda-onwindows-2ee9c39b5c44

**Create and activate a virtual environment**
```python
conda create --name my_env
conda activate my_env
```

**Python 3.8**
```python
conda install python=3.8
```

**CUDA 10.1**
```python
conda install -c anaconda cudatoolkit=10.1
```
'conda install -c anaconda cudatoolkit' This will give you the latest version (11.0 as of 210716) but, conda only support tensorflow 2.3 at the moment So you can see the toolkit you need here https://www.tensorflow.org/install/source
For TensorFlow 2.3 it's 10.1.

**cuDNN**
```python
conda install -c anaconda cudnn
```
Here you don't specify cuDNN version, because it will install the correct one considering the CUDA version you installed.

**Tensorflow 2.3**
```python
conda install pip
pip install tensorflow-gpu==2.3
```
Because of tensorflow 2.3 we can't use 3.9 yet: https://www.tensorflow.org/install/pip