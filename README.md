. Dataset
3.1. Source
The dataset used is the Sign Language MNIST dataset, consisting of:
•	Training Set: 27,455 grayscale images (28x28 pixels).
•	Test Set: 7,172 grayscale images (28x28 pixels).
Each image represents a hand sign corresponding to one of the 26 letters.
3.2. Data Preprocessing
1.	Normalization: Pixel values were normalized to the range [0, 1] to ensure faster convergence during training.
2.	Reshaping: Images were reshaped to (28, 28, 1) to match the input shape of the CNN.
3.	Data Augmentation:
o	Rotation, zoom, width/height shifts, and horizontal flipping were applied to enhance model generalization.
________________________________________
4. Machine Learning Model
4.1. Architecture
A Convolutional Neural Network (CNN) was designed with the following layers:
1.	Input Layer: Accepts images of size (28, 28, 1).
2.	Convolutional Layers:
o	Two Conv2D layers with ReLU activation for feature extraction.
3.	Pooling Layers:
o	MaxPooling layers to reduce spatial dimensions.
4.	Dense Layers:
o	A fully connected layer with 512 neurons for high-level feature representation.
5.	Output Layer:
o	A softmax layer with 26 neurons corresponding to the alphabet classes.
4.2. Compilation and Training
•	Optimizer: Adam (adaptive learning rate).
•	Loss Function: Sparse categorical crossentropy.
•	Metrics: Accuracy.
•	Epochs: 30.
•	Batch Size: 32.
________________________________________
5. Implementation
5.1. Libraries and Tools
•	Python: Programming language.
•	TensorFlow/Keras: For model training and prediction.
•	OpenCV: For image processing and real-time webcam integration.
•	NumPy and Matplotlib: For numerical computation and visualization.
5.2. Workflow
1.	Training: The CNN model was trained on the preprocessed dataset and achieved over 90% accuracy on the test set.
2.	Model Saving: The trained model was saved in HDF5 format (.h5) for easy reuse.
3.	Image Preprocessing:
o	Images were resized, normalized, and sharpened to improve clarity.
4.	Real-Time Prediction:
o	Using OpenCV, frames from the webcam were processed and passed to the model for predictions.
________________________________________
6. Real-Time Hand Sign Prediction
6.1. Steps
1.	Capture Video Feed: The webcam captures video frames in real-time.
2.	Preprocess Each Frame:
o	Convert to grayscale.
o	Resize to 28x28 pixels.
o	Normalize pixel values to [0, 1].
3.	Predict:
o	The preprocessed frame is fed into the CNN for prediction.
o	The model outputs a probability distribution over the 26 classes.
4.	Display Results:
o	The predicted letter and confidence score are displayed on the video feed.
6.2. Enhancing Blurry Images
Blurry frames were enhanced using:
1.	Gaussian Blur: Reduces noise while preserving edges.
2.	Sharpening: Highlights edges using a weighted combination of the original and blurred images.
3.	Histogram Equalization: Improves contrast and visibility.
________________________________________
7. Results
7.1. Model Performance
•	Training Accuracy: ~92%
•	Validation Accuracy: ~90%
•	Test Accuracy: ~89%
7.2. Real-Time Performance
•	The system achieves consistent predictions for well-lit and clear images.
•	Challenges occur with occluded or poorly illuminated hand signs.
________________________________________
8. Applications
•	Sign Language Translation: Enables communication for the hearing impaired.
•	Educational Tools: Assists in teaching sign language to children.
•	Human-Computer Interaction: Provides a gesture-based control system for devices.
________________________________________
9. Limitations
1.	Lighting Sensitivity: Poor lighting conditions reduce prediction accuracy.
2.	Dynamic Gestures: Cannot recognize gestures requiring motion (e.g., J and Z).
3.	Occlusions: Partially visible hand signs are not classified accurately
