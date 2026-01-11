# STM32 Handwritten Digit Recognition

This project implements a real-time **Handwritten Digit Recognizer** on an **STM32F429 Discovery Board**. It leverages the **X-CUBE-AI** expansion pack to deploy a neural network trained on the **MNIST dataset** directly onto the microcontroller's "bare-metal" environment.

## Overview

The application enables users to draw a digit (0–9) on the board's integrated touchscreen. By pressing the user button, the system captures the drawing, processes it into a  grayscale format, and runs an inference using an on-device neural network to predict the digit with high confidence.

## Hardware Requirements

* **Microcontroller:** STM32F429I-DISC1 (Cortex-M4 @ 180MHz, 2MB Flash, 256KB RAM).
* **Display:** 2.4" QVGA TFT LCD with resistive touchscreen.
* **External Memory:** 64-Mbit SDRAM (used for the LCD frame buffer).

## Software Stack

* **IDE:** STM32CubeIDE.
* **AI Framework:** STM32Cube.AI (X-CUBE-AI).
* **Libraries:** * BSP (Board Support Package) for LCD and Touchscreen drivers.
* HAL (Hardware Abstraction Layer).

## Technical Implementation

### 1. The Neural Network

The model is a Convolutional Neural Network (CNN) trained on the MNIST dataset.

* **Input Layer:**  (Grayscale).
* **Output Layer:** 10 Softmax classes (Digits 0–9).
* **Optimization:** The model was compressed and quantized to fit the flash constraints of the STM32F429.

### 2. Digital Signal Processing (DSP) & Pre-processing

Because the LCD drawing area ( pixels) is much larger than the AI input (), a custom pre-processing pipeline was implemented in C:

* **Downsampling:** An  LCD pixel block is averaged into a single AI pixel to reduce noise.
* **Normalization:** Pixel values are scaled from 0–255 to a `0.0f - 1.0f` float range.
* **Row-Major Mapping:** Corrected coordinate orientation to ensure the AI "sees" the digit upright, matching the training data distribution.

### 3. Memory Management

The LCD frame buffer is located in the external SDRAM to free up internal SRAM for the AI activations and heap requirements. The **CRC peripheral** is enabled as a requirement for the X-CUBE-AI runtime to validate the model's integrity.

## Project Structure

* `/Core/Src/main.c`: Main application logic and state machine.
* `/Core/Src/syscalls.c`: UART redirection for `printf` debugging.
* `/X-CUBE-AI/App`: Auto-generated AI inference files and model weights.
* `digit_recognition.h`: Header for AI input/output buffer definitions.

## Usage

1. **Draw:** Use your finger or a stylus to draw a digit within the gray boundary box on the LCD.
2. **Predict:** Press the **Blue User Button**.
3. **View:** The result and confidence percentage will appear on the LCD and be sent via UART to the Serial Console (115200 baud).
4. **Reset:** The screen automatically clears 2 seconds after a successful prediction.

### Future Improvements

* Add a "Clear" button on the touchscreen GUI.
* Implement EMNIST for character recognition (A-Z).
* Integrate DMA2D (Chrom-ART) to speed up screen clearing and downsampling.

## Demonstration Video
https://youtu.be/4zmha_HqCck?si=w59CHnKm0M7oy51r
