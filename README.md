# SIMULATION-OF-AUTOCORRELATION-AND-PSD-USING-SCILAB-1
# AIM:

Write a program for Autocorrelation and PSD of signals in SCILAB and verify Wiener-Khinchin relation.

# EQUIPMENTS Needed:

.Computer with i3 Processor

.SCI LAB

# THEORY:

The Wiener-Khinchin theorem states that the power spectral density of a wide sense stationary random process is the Fourier transform of the corresponding autocorrelation function.

# Algorithm:

1.Load or Define the Signal: Input your time-domain signal.

2.Compute Autocorrelation: Calculate the autocorrelation function of the signal.

3.Compute Power Spectral Density (PSD): Estimate the PSD of the signal, either directly using a method like Welch’s periodogram or by using the Fourier transform of the autocorrelation.

4.Plot Results: Visualize the autocorrelation function and PSD.

# PROCEDURE:

Refer Algorithms and write code for the experiment.

Open SCILAB in System

Type your code in New Editor

Save the file

Execute the code

If any Error, correct it in code and execute again

Verify the generated waveform using Tabulation and Model Waveform

# PROGRAM:
```
clc;
clear;
close;

t = 0:0.01:2*%pi;
x = 10*cos(3*t);

subplot(3,2,1);
plot(t,x);
xgrid();
title("Input Cosine Signal");
xlabel("Time");
ylabel("Amplitude");

au = xcorr(x,x);
subplot(3,2,2);
plot(au);
xgrid();
title("Auto-Correlation");
xlabel("Lag");
ylabel("Correlation");

v = fft(au);
subplot(3,2,3);
plot(abs(v));
xgrid();
title("FFT of Auto-Correlation");
xlabel("Frequency");
ylabel("Magnitude");

fw = fft(x);
subplot(3,2,4);
plot(abs(fw));
xgrid();
title("FFT of Input Signal");
xlabel("Frequency");
ylabel("Magnitude");

fw2 = (abs(fw)).^2;
subplot(3,2,5);
plot(fw2);
xgrid();
title("Power Spectral Density");
xlabel("Frequency");
ylabel("Power");
```
# OUTPUT:
<img width="1599" height="1543" alt="image" src="https://github.com/user-attachments/assets/2ad708cb-8a37-4370-8f68-0a96ea9b4788" />

# RESULT:
Thus the simulation of auto correlation and PDS are successfully generated using scilab
