# IMAGE-STEGANOGRAPHY
# Image Steganography Using C

## Project Description
Image Steganography is a technique used to hide secret information inside an image without significantly changing its appearance.

This project implements image steganography using the C programming language. It uses the Least Significant Bit (LSB) technique to encode secret messages into an image and decode the hidden message from the encoded image.

## Features
- Encode secret messages into an image.
- Decode hidden messages from an encoded image.
- Uses the Least Significant Bit (LSB) technique.
- Supports BMP image files.
- Preserves the visual appearance of the original image.
- Provides secure message hiding through image processing.

## Technologies Used
- Programming Language: C
- File Handling
- Pointers
- Bitwise Operators
- Structures
- Image Processing
- Least Significant Bit (LSB) Technique

## Working Principle

### Encoding
1. Read the source image.
2. Read the secret message.
3. Convert message characters into binary.
4. Store message bits in the Least Significant Bits of image pixel bytes.
5. Generate the stego image containing the hidden message.

### Decoding
1. Read the encoded image.
2. Extract the Least Significant Bits.
3. Reconstruct the hidden message.
4. Display the decoded secret information.

## Project Structure

```text
Image-Steganography/
│
├── main.c
├── encode.c
├── decode.c
├── common.h
├── types.h
└── Makefile
```

## Compilation and Execution

Compile the project:

```bash
make
```

Run the program:

```bash
./a.out
```

## Applications
- Confidential data communication
- Information hiding
- Digital security
- Secure message transmission
- Data protection

## Learning Outcomes
- Understanding file handling in C.
- Practical implementation of bitwise operations.
- Learning image file processing.
- Understanding the LSB steganography technique.
- Improving problem-solving and programming skills.

## Author
**Nanda Royal**

GitHub: https://github.com/nandaroyal442
