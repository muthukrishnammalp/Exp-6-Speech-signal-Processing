# Exp-6-Speech-signal-Processing

AIM:
To perform and verify speech recognition using SCILAB.
APPARATUS REQUIRED:
PC installed with SCILAB.

PROGRAM:
```
clc;
clear;

// Read speech signal
try
    folder = get_absolute_file_path();
catch
    folder = pwd();
end

wav = fullfile(folder, "Speech.wav");

if isfile(wav) then
    [a, Fs] = wavread(wav);
    x = a(1,:);
else
    // Generate a vowel-like signal
    Fs = 16000;
    t = (0:31999)/Fs;
    p = 2*%pi*120*t;
    x = (sin(p)+0.6*sin(5*p)+0.3*sin(9*p)).*sin(2*%pi*t).^2;
end

// Sampling parameters
N = length(x);
t = (0:N-1)/Fs;

// Adding noise
noise = 0.06*sin(2*%pi*5000*t);
xn = x + noise;

// FIR Low Pass Filter
h = wfir("lp",65,[3400/Fs 0],"hm",[0 0]);
h = h/sum(h);

// Filtered speech
y = conv(xn,h,"same");

// Frequency spectrum
k = 1:(floor(N/2)+1);
f = (k-1)*Fs/N;

A = 20*log10(abs(fft(xn,-1))/N + 1e-7);
B = 20*log10(abs(fft(y,-1))/N + 1e-7);

// SNR calculation
s1 = 10*log10(sum(x.^2)/sum((xn-x).^2));
s2 = 10*log10(sum(x.^2)/sum((y-x).^2));

mprintf("SNR Before = %.2f dB\n",s1);
mprintf("SNR After = %.2f dB\n",s2);

// Graphical output
scf(0);
clf();

// Original speech
subplot(2,2,1);
plot(t,x,"b-");
xtitle("Original Speech","Time (s)","Amplitude");

// Noisy speech
subplot(2,2,2);
plot(t,xn,"r-");
xtitle("Noisy Speech","Time (s)","Amplitude");

// Filtered speech
subplot(2,2,3);
plot(t,y,"g-");
xtitle("Filtered Speech","Time (s)","Amplitude");

// Magnitude spectrum
subplot(2,2,4);
plot(f,A(k),"r-",f,B(k),"b-");
xtitle("Magnitude Spectrum","Frequency (Hz)","Magnitude (dB)");
legend("Noisy","Filtered");
```
OUTPUT:
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/322f09fe-6ebe-4575-a241-f4b23aad6b2c" />

RESULT:
Thus the speech recognition using SCILAB was performed and verified.
