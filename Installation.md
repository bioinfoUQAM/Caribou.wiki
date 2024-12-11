The Caribou analysis pipeline was developped using Python3 and can be easily installed through python wheels. The repo must be cloned first and then the package can be installed using the following commands lines in the desired folder :
```
git clone https://github.com/bioinfoUQAM/Caribou.git
pip install path/to/Caribou/
```

## Dependencies
The Caribou analysis pipeline is packed with executables for all dependencies that cannot be installed through the python wheel. These dependencies are:
- [KronaTools](https://github.com/marbl/Krona/tree/master/KronaTools)

## [Recommended] GPU acceleration
The learning process of machine learning models can be accelerated by using a GPU especially for Neural Networks and is strongly recommended should the user want to retrain a model.

To install GPU dependencies on your machine, refer to following tutorials for installation :
- [CUDA](https://developer.nvidia.com/cuda-downloads)
- [cudnn](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html)
- [GPU for tensorflow](https://www.tensorflow.org/install/gpu)

## [Recommended] Python virtual environment
It is recommended to use the analysis pipeline in a virtual environment to be sure that no other installed package can interfere.

Here is an example of linux command shell to install Caribou in a new virtual environment by modifying the paths:

```
python3 -m venv /path/to/your/environment/folder

source /path/to/your/environment/folder/bin/activate

pip install --no-index --upgrade pip

pip install /path/to/downloaded/Caribou/folder
```

To access it's virtual environment later on, the user will only need to run the following two commands:

```
source /path/to/your/environment/folder/bin/activate
```
