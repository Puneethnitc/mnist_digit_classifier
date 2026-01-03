MNIST Digit Classifier

Overview
This project implements an end to end digit classification pipeline using the MNIST dataset and a Convolutional Neural Network.
The pipeline takes an image of a handwritten digit as input and outputs the predicted digit as text.

Dataset
The MNIST handwritten digit dataset is used.
It consists of 60,000 training images and 10,000 test images.
Each image is a 28 by 28 grayscale image representing a digit from 0 to 9.

Model
A Convolutional Neural Network is used for classification.
The architecture consists of two convolutional layers followed by fully connected layers.
The model is trained using Cross Entropy Loss and the Adam optimizer.

Pipeline
The complete pipeline follows these steps.
An image of a digit is given as input.
The image is preprocessed to align with the MNIST format.
The processed image is passed through the trained model.
The model outputs the predicted digit as text.

Preprocessing Strategy
The input image is converted to grayscale.
Color inversion is applied only when the background is light.
Light blurring is applied only when the image has very sharp edges.
The image is resized to 28 by 28 pixels.
Pixel values are normalized using MNIST dataset statistics.
This approach ensures that MNIST images are not altered while non MNIST images are adapted to match the MNIST distribution.

Results
The trained model achieves approximately 98.95 percent accuracy on the MNIST test dataset.
It performs reliably on MNIST and MNIST like images.

Notes
The model is trained specifically on the MNIST dataset.
Due to differences in data distribution it may not generalize perfectly to all real world handwritten digit images.
