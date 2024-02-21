# Welcome to the TextToImageGeneration wiki!

## Introduction:
This document provides an overview and explanation of a simple Graphical User Interface (GUI) for generating images from text using a pre-trained model. The code is written in Python and utilizes the Tkinter library for the GUI, the Pillow (PIL) library for image manipulation, and a pre-trained model from the diffusers library for image generation.

## Libraries Used:
tkinter (as tk):
<br>**Tkinter** is a standard GUI (Graphical User Interface) library in Python.</br>

<br>PIL (Python Imaging Library) - ImageTk:</br>
<br>The **ImageTk** module from the Pillow library is used for handling images within the Tkinter GUI.</br>

<br>**torch**:</br>
<br>**PyTorch** is a popular machine learning library used for building and training deep learning models.</br>

<br>**diffusers**:</br>
<br>The **diffusers** library is used for Stable Diffusion-based image generation. The specific model used is "CompVis/stable-diffusion-v1-4."</br>


## Configuration (CFG Class):
<br>**device**:</br>
<br>Specifies whether the code should run on the CPU ("cpu").</br>

<br>**seed**:</br>
<br>A seed value (42) used for reproducibility.</br>

<br>**generator**:</br>
<br>Initializes a random number generator with the specified seed.</br>

<br>**image_gen_steps**:</br>
<br>Number of steps for image generation (35).</br>

<br>**image_gen_model_id**:</br>
<br>Identifier for the pre-trained image generation model.</br>

<br>**image_gen_size**:</br>
<br>Desired size of the generated image (2048x2048 pixels).</br>

<br>**image_gen_guidance_scale**:</br>
<br>A scale parameter used in image generation (set to 9).</br>

<br>**Model Initialization**:</br>
<br>The StableDiffusionPipeline model is created using the specified pre-trained model identifier. The model is configured to run on the CPU and with a specific torch data type and precision. The model is moved to the specified device (CPU in this case).</br>

## GUI Creation:

<br>**Tkinter Window**:</br>
<br>A Tkinter window is created with the title "Text to Image Generation."</br>

<br>**Input Entry**:</br>
<br>A text entry box is provided for the user to input text.</br>

<br>**Generate Button**:</br>
<br>A button labeled "Generate" triggers the image generation process when clicked.</br>

<br>**Canvas**:</br>
<br>A canvas is included for displaying the generated image.</br>

## Image Generation Function:

**generate_image()**:
<br>Clears the canvas.</br>
<br>Retrieves the input text from the entry box.</br>
<br>Uses the pre-trained model to generate an image based on the input text.</br>
<br>Resizes the generated image to the specified dimensions.</br>
<br>Displays the image on the canvas.</br>
<br>**clear_canvas()**:</br>
Clears the content of the canvas.

## Running the GUI:

Main Loop:
<br> The main loop (window.mainloop()) keeps the GUI running and responsive.</br>
<br>User Interaction:</br>
<br> Users can input text, click the "Generate" button, and view the resulting image on the canvas.</br>

## Conclusion:

This GUI provides a user-friendly interface for generating images from text using a Stable Diffusion-based model. Users can experiment with different input texts and observe the corresponding image generations in real-time.
