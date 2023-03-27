Welcome to the Kunstzeal wiki!
This wiki will be aimed to shed some light into how Kunstzeal works.

## Building Instructions
Install pip requirements by using the command:

`pip install -r requirements.txt`

**Note:** torch installs a build for CUDA by default. If you're using an AMD GPU please consult the [PyTorch installation page](https://pytorch.org/get-started/locally/).

### CNN
To train and test the CNN, run the commands:

`cd src/cnn/`

`python3 cnn.py`

Training parameters can be edited from [lines 12-15](https://github.com/jpcarreon/Kunstzeal/blob/master/src/cnn/cnn.py#L12-L15).

The architecture to train can be changed in [lines 34-35](https://github.com/jpcarreon/Kunstzeal/blob/master/src/cnn/cnn.py#L34-L35).

### UI
To run the Kunstzeal UI, download `D1.pt` from the [trained models section](#trained-models) and place it in `src/ui`.

Run the commands:

`cd src/ui/`

`python3 main.py`

### Deployment
Kunstzeal uses [cx_Freeze](https://cx-freeze.readthedocs.io/en/latest/) to deploy the UI as a standalone application. In order to package Kunstzeal, use the build command:

`cd src/ui/`

`python3 setup.py build`

## CNN Details
Kunstzeal's integral part is the pre-trained CNN model. It is used to accurately label input audio files based on their spectrograms. PyTorch was used in order to perform the training and testing phase. The CNN architecture is as follows:
- Input: 256x256x3
- Convolution_1 (5x5 kernel; 64 features): 252x252x64
- MaxPool_1 (2x2 kernel; 2 stride): 126x126x64
- Convolution_2 (5x5 kernel; 128 features): 122x122x128
- MaxPool_2 (2x2 kernel; 2 stride): 61x61x128
- Convolution_3 (3x3 kernel; 256 features): 59x59x256
- MaxPool_3 (2x2 kernel; 2 stride): 29x29x256
- Convolution_4 (3x3 kernel; 512 features): 27x27x512
- MaxPool_4 (2x2 kernel; 2 stride): 13x13x512
- Convolution_5 (3x3 kernel; 512 features): 11x11x512
- MaxPool_5 (2x2 kernel; 2 stride): 5x5x512
- FullyConnected_1 (12800 input; 256 output)
- FullyConnected_2 (256 input; 256 output)
- FullyConnected_3 (256 input; 5 output)

![architecture](https://files.catbox.moe/1mpc1w.png)

Dataset composed of 3110 spectrograms with 622 per class (FLAC, V0, 320K, 192K, 128K). The dataset was randomly split to 80% training data and 20% testing data. The training parameters are as follows:
- Epochs = 100
- Batch Size = 32
- Learning Rate = 0.001
- Momentum = 0.9

The accuracy of the current model (D1.pt) are:
- FLAC: 110/113 = 97.35%
- V0  : 118/120 = 98.33%
- 320K: 115/118 = 97.46%
- 192K: 129/131 = 98.47%
- 128K: 140/140 = 100%

![confusionMatrix](https://files.catbox.moe/88yd3k.png)

## Downloadables and Miscellaneous Files
### Datasets
1. [Spectrogram Dataset (n=3110)](https://mega.nz/file/BQRl2JBL#ivABUMKaXPhWdlkFxwrmTOqc5Bfj6QNoGq0XqSMysAk)
2. [Spectrogram Dataset (n=160)](https://mega.nz/file/BIoDCIyB#wIjJ4tipBH0xlZCpKxh4-uDuugUwAkwTaLX5L6Haycc)

### Trained Models
https://mega.nz/folder/hI5mEIDS#eAui9ZEfMAv3johmu6iSRg

### Accuracy Record of Tested Models
https://docs.google.com/spreadsheets/d/1UrUlfmtb40zjIpW-Wg3Bh84pzPsWpO0IRdYPO_86e7k/edit?usp=sharing

