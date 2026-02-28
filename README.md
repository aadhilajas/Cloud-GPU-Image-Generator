# 🎨 AI Image Generator

A simple, web-based Text-to-Image generation application built with Python, Gradio, and Hugging Face's `diffusers` library. This project is designed to run seamlessly on Google Colab's free GPU tier, allowing anyone to generate high-quality images without needing expensive local hardware.

## 🚀 Features
* **Text-to-Image Generation:** Powered by Stable Diffusion v1.5.
* **Interactive UI:** A clean, user-friendly web interface built with Gradio.
* **Customizable Parameters:** Users can control the prompt, negative prompt, and inference steps.
* **Public Sharing:** Generates a temporary public URL so you can access the app from any device.

## 📋 Prerequisites
To run this project, you will need:
* A Google Account (to use Google Colab).
* No local GPU is required!

## 🛠️ Setup & Installation

**1. Open Google Colab**
Create a new notebook at [colab.research.google.com](https://colab.research.google.com/).

**2. Enable GPU Acceleration**
Before running any code, you must enable the GPU:
* Go to the top menu and select **Runtime** > **Change runtime type**.
* Under **Hardware accelerator**, select **T4 GPU**.
* Click **Save**.

**3. Install Dependencies**
Create a code cell and run the following command to install the required libraries:
```bash
!pip install gradio diffusers transformers accelerate torch
