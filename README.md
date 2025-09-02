# Chaos-Based Image Encryption
This project is a Python-based image encryption and decryption tool that uses the logistic map, a concept from chaos theory, to generate a dynamic key for pixel manipulation.

# Features
Chaos-Based Encryption: The core of the encryption method is the chaotic logistic map. This map generates a sequence of pseudo-random numbers that are used to modify the pixel values of the image.

Dynamic Key Generation: The encryption key is not a static value. It is generated from a user-provided passphrase and is used to initialize the chaotic map, ensuring that the encryption process is different each time, even with the same passphrase.

Simple User Interface: A basic GUI built with tkinter allows users to select a .bmp image file and enter a 10-character key to perform encryption or decryption.

Image Handling: The program reads a bitmap (.bmp) image, performs the encryption/decryption, and saves the modified image, overwriting the original file.

# How It Works
Encryption
Key Processing: The user provides a 10-character key. This key is processed to generate two initial values, X_0 and Y_0, for the logistic map.

Chaotic Map Generation: Using Y_0 and a chaotic parameter (r=3.9999), a sequence of chaotic real numbers is generated using the logistic map formula: $x\_{n+1} = r \* x\_n \* (1 - x\_n)$. The sequence length is equal to the total number of pixels in the image.

Pixel Modification: Each pixel's color values (R, G, B) are modified by performing a bitwise XOR operation with specific characters from the user-provided key and a normalized chaotic value.

Image Saving: The modified pixels are used to create a new image, which is then saved, replacing the original file.

Decryption
Decryption works by applying the exact same process as encryption. Because the encryption method uses a bitwise XOR operation, applying the same operation with the same key and chaotic value a second time will revert the pixels to their original state. This is a common property of the XOR function: A
oplusB
oplusB=A.

# Requirements
The project uses the following Python libraries:

numpy

matplotlib

Pillow (PIL)

tkinter

# You can install these dependencies using pip:

pip install numpy matplotlib pillow
# File Structure
main.py: The main script that runs the GUI and handles user interaction.

encrypt.py: Contains the core logic for the encryption and decryption process, including reading/saving images and calling other modules.

encryptcalculate.py: Implements the pixel-level encryption/decryption logic using a simple XOR operation.

keygen.py: A helper script for generating a key sequence from the logistic map.

initalvaluegen.py: Generates the initial values (X_0 and Y_0) for the logistic map from the user's key.

logisticmap.py: A utility to generate the chaotic sequence of numbers.

realnum.py: Another utility for generating a sequence of real numbers from the chaotic map.

encryptkey.py: Processes the user's input key to derive a modified key for use in the encryption process.

encrypted.bmp and decrypted.bmp: Example images showing the encrypted and decrypted state of an image.

# How to Run
1. Ensure you have all the required libraries installed.

2. Place all the Python files (.py) in the same directory.

3. Run the main script from your terminal:
 python main.py
4. A GUI window will open. Use the "Browse" button to select a .bmp image.

5. Enter a 10-character key in the "Key" field.

6. Click "Encrypt" or "Decrypt" to process the image.