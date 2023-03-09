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

Dataset composed of 3110 spectrograms with 622 per class (FLAC, V0, 320K, 192K, 128K). The dataset was randomly split to 80% training data and 20% testing data. The training parameters are as follows:
- Epochs = 100
- Batch Size = 32
- Learning Rate = 0.001
- Momentum = 0.9

The accuracy of this model (D1.pt) are:
- FLAC: 110/113 = 97.35%
- V0  : 118/120 = 98.33%
- 320K: 115/118 = 97.46%
- 192K: 129/131 = 98.47%
- 128K: 140/140 = 100%