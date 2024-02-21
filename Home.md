# Welcome to the TextToImageGeneration wiki!

## Introduction:
This document provides an overview and explanation of a simple Graphical User Interface (GUI) for generating images from text using a pre-trained model. The code is written in Python and utilizes the Tkinter library for the GUI, the Pillow (PIL) library for image manipulation, and a pre-trained model from the diffusers library for image generation.

## Libraries Used:
tkinter (as tk):

**Tkinter** is a standard GUI (Graphical User Interface) library in Python.
PIL (Python Imaging Library) - ImageTk:

The **ImageTk** module from the Pillow library is used for handling images within the Tkinter GUI.
torch:

**PyTorch** is a popular machine learning library used for building and training deep learning models.
diffusers:

The **diffusers** library is used for Stable Diffusion-based image generation. The specific model used is "CompVis/stable-diffusion-v1-4."


## Configuration (CFG Class):
**device**:
Specifies whether the code should run on the CPU ("cpu").
**seed**:
A seed value (42) used for reproducibility.
**generator**:
Initializes a random number generator with the specified seed.
**image_gen_steps**:
Number of steps for image generation (35).
**image_gen_model_id**:
Identifier for the pre-trained image generation model.
**image_gen_size**:
Desired size of the generated image (2048x2048 pixels).
**image_gen_guidance_scale**:
A scale parameter used in image generation (set to 9).
**Model Initialization**:
The StableDiffusionPipeline model is created using the specified pre-trained model identifier. The model is configured to run on the CPU and with a specific torch data type and precision. The model is moved to the specified device (CPU in this case).

## GUI Creation:

**Tkinter Window**:
A Tkinter window is created with the title "Text to Image Generation."
**Input Entry**:
A text entry box is provided for the user to input text.
**Generate Button**:
A button labeled "Generate" triggers the image generation process when clicked.
**Canvas**:
A canvas is included for displaying the generated image.

## Image Generation Function:
**generate_image()**:
Clears the canvas.
Retrieves the input text from the entry box.
Uses the pre-trained model to generate an image based on the input text.
Resizes the generated image to the specified dimensions.
Displays the image on the canvas.
**clear_canvas()**:
Clears the content of the canvas.

**Running the GUI**:
Main Loop:
The main loop (window.mainloop()) keeps the GUI running and responsive.
User Interaction:
Users can input text, click the "Generate" button, and view the resulting image on the canvas.

**Conclusion**:
This GUI provides a user-friendly interface for generating images from text using a Stable Diffusion-based model. Users can experiment with different input texts and observe the corresponding image generations in real-time.
