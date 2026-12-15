# Handwritten digit recognition with KNN

**Python · scikit-learn · OpenCV · MNIST**

[Open the notebook](Digits_recognition_knn.ipynb) · [View my portfolio](https://fardiiin.github.io/#work)

Can a classifier trained on standardized digit images recognize a number I wrote on paper? I tested a three-neighbor classifier on MNIST, then used OpenCV to prepare a photograph of my handwriting for the same model.

## Results

The saved notebook run achieved **97.05% accuracy** on 10,000 MNIST test images. That corresponds to 9,705 correct predictions and 295 errors. The model also recognized my handwritten **9**.

| Photo used in the notebook | Additional sample |
| :---: | :---: |
| <img src="my_9.jpg" width="150" alt="Handwritten nine on paper"> | <img src="my_4.jpg" width="150" alt="Handwritten four on paper"> |
| Predicted **9** | Available to try |

The accuracy figure applies to MNIST. A single correct prediction on a photo leaves open how well the model handles different handwriting, lighting and camera angles.

## How the classifier works

1. **Prepare the examples.** I loaded 60,000 training images and 10,000 test images through Keras. I divided pixel values by 255 and flattened each 28 × 28 image into 784 features.
2. **Compare nearby examples.** For each new image, scikit-learn’s `KNeighborsClassifier` looks up the three closest training examples and votes on the digit.
3. **Process the photo.** I loaded [my_9.jpg](my_9.jpg) in grayscale, applied a threshold of 120, inverted the colors and resized the image to 28 × 28 pixels. I then scaled and flattened it just like the training images.

## Try it locally

Download this folder with both JPG files beside the notebook. From the folder, run these commands in a Python environment compatible with TensorFlow.

```sh
python -m pip install jupyterlab tensorflow scikit-learn opencv-python numpy pandas matplotlib
python -m jupyter lab Digits_recognition_knn.ipynb
```

Run the cells in order. Keras downloads MNIST on first use if it is not cached. The model is fitted in memory, and the optional export cell is commented out.

To test [my_4.jpg](my_4.jpg), change the filename in the `cv2.imread` cell and rerun the image processing and prediction cells. Compare the processed image with an MNIST example to see how stroke thickness, contrast and alignment affect the input.
