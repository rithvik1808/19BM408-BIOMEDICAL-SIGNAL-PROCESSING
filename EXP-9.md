# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 02 43 PM" src="https://github.com/user-attachments/assets/319dcf84-247c-4a69-b3a2-f3d81766420f" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 02 44 PM" src="https://github.com/user-attachments/assets/2a91e198-18c0-4150-b89d-626a47c4f935" />

# OUTPUT GRAPH :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 02 43 PM (1)" src="https://github.com/user-attachments/assets/035dec40-1999-4b7f-92ef-728654c8e6db" />

# RESULT :
The FIR filter was designed using Hanning window.
