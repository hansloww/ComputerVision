Edge Detection Algorithms — Project Overview

-This project implements three edge-detection algorithms based on:
  . First derivative (gradient / Sobel approximation)
  . Second derivative (Laplacian)
  . Structure tensor (with approximated eigenvalues)

-All methods operate on grayscale images and use a custom Gaussian blur and manually implemented convolution filters. To unify processing, a simple pipeline was developed, and an interactive image-upload tool allows users to test each algorithm easily.
At the end, the binary edge maps of all three methods are displayed side by side.


Full explanations, formulas, implementation details, and examples, are in the the Jupyter Notebook included.
