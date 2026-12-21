# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 01 43 PM" src="https://github.com/user-attachments/assets/85e2f345-224f-4a8c-9a1f-47e322cee301" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 01 44 PM" src="https://github.com/user-attachments/assets/24cdfc7f-cf82-4340-9419-f38c7d9903cd" />

# OUTPUT GRAPH :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 01 43 PM (1)" src="https://github.com/user-attachments/assets/fa24cf96-3873-46a5-9f74-d61b15ad1b2d" />

# RESULT :
The FIR filter was designed using Hamming window .

