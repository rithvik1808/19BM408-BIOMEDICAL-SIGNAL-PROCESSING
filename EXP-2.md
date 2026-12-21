# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
1) Start the program
2) Define the discrete-time signal x(n)
3) Find the length of the signal
4) Compute the DFT using fft()
5) Calculate magnitude spectrum using abs()
6) Plot the DFT using stem()
7)Stop the program

# MATLAB CODE :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 11 57 47 AM" src="https://github.com/user-attachments/assets/cf1984f3-23ab-4de2-be76-bac8d22b8616" />

# OUTPUT GRAPH :
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 11 57 47 AM (1)" src="https://github.com/user-attachments/assets/1fb0a524-e35f-4364-83ee-24b3a7a60383" />

# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-21 at 11 57 48 AM" src="https://github.com/user-attachments/assets/178edc46-59ff-414f-831a-1e45ef76fa6b" />


