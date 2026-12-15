# Exp-6-Speech-signal-Processing

# AIM:
To perform and verify speech recognition using SCILAB.

# APPARATUS REQUIRED:
PC installed with SCILAB.

# PROGRAM:
~~~scilab
clc;
clear;
close;

// Sampling frequency
Fs = 8000;

// Record speech for 5 seconds
disp("Speak now...");
x = rec(5, Fs);
disp("Recording Completed");

// Plot speech signal
t = (0:length(x)-1)/Fs;
plot(t, x);
xlabel("Time (seconds)");
ylabel("Amplitude");
title("Recorded Speech Signal");

// Play the recorded speech
playsnd(x, Fs);

// Simple verification
disp("Speech signal recorded and played successfully.");
~~~

# OUTPUT:

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/f4aac1a7-10b4-4570-8adf-7e30ca2ec5da" />


RESULT:
Thus the speech recognition using SCILAB was performed and verified.
