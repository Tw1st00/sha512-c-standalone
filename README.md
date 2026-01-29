Standalone SHA-512 Implementation in C
This is a minimalist, portable implementation of the SHA-512 hashing algorithm written in pure C. It is designed to be easily dropped into any project without requiring external libraries like OpenSSL.

✨ Features
Zero Dependencies: Only uses standard C headers (stdint.h, stdio.h, etc.).

Single File: Everything you need is in sha512.c.

FIPS 180-4 Compliant: Produces hashes that match standard tools like sha512sum.

Input Sanitization: Automatically handles trailing newlines from console input for accurate hashing.

🚀 Quick Start
Compile:
gcc sha512.c -o sha512
Run:
./sha512 "your string here"
