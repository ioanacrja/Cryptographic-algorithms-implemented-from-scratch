This project contains 3 cryptographic algorithms (AES-256, ChaCha20, RSA-2048) implemented from scratch in C, with no external libraries.
Every algorithm was tested by encrypting a file and checking that decryption produces an identical copy of the original, verified by comparing SHA-256 checksums.
All tests passed, including edge cases for AES, large-file tests for both AES and ChaCha20 on 4 GB files, and a 2 MB random file for RSA.
