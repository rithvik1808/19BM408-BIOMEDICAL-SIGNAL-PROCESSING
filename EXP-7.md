# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 01 37 PM" src="https://github.com/user-attachments/assets/41e1977b-85d2-4508-b81d-93f4e218dba4" />


# OUTPUT GRAPH :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 12 01 36 PM" src="https://github.com/user-attachments/assets/dca25e7f-c2b1-4b9f-917f-74030e50faa5" />

# RESULT :
The FIR filter was designed using Rectangular window.
