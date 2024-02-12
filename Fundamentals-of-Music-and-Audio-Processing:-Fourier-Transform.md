# Fundamentals of Music and Audio Processing: Fourier Transform
Author: Ian Wells
***

# Introduction
Audio processing is an essential element of music and sound production.  Utilizing a wide range of techniques, sound engineers can filter and transform sound to achieve desired outputs.  In the sphere of music production, audio processing is instrumental in removing noise, adjusting EQ, and creating enjoyable songs or scores.  This article will explore basic sound processing by defining sound, describing the fourier transform, and providing sample python code for sound processing techniques (frequency domain analysis and low pass filtration).  

***

# Understanding Sound

By definition, sound is a longitudinal wave that travels through a medium (gas, liquid, or some solid).  In most practical cases, the noises humans hear propagate through air.  Created by vibrating objects, these waves can be thought of as compressions and rarefactions within a medium.  When a person hears sound, longitudinal waves vibrate the eardrum to create auditory sensations in the brain.  Sound waves can be represented in the time domain by plotting amplitude vs time on an xy plot.  Amplitude, more specifically, is defined as the amount of work required to generate the energy that sets a medium’s particles in motion. 

<img width="400" alt="Screen Shot 2024-02-11 at 5 09 19 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/c881460f-cadb-4f21-8938-3ec8ea301b27">

> Figure 1: Amplitude vs Time Plot for a Sound Wave[?]

The frequency of a wave is thought of as the amount of vibrations per second.  Mathematically, the relation between wavelength and frequency is defined by the following equation: `f = 1/T`. Where frequency is the inverse of a period.  

The frequency components of a sound wave determine the pitch of particular noise.  For example, the note ‘A’ is a characteristic sound wave with frequency 440 Hz.  

<img width="400" alt="Screen Shot 2024-02-11 at 5 20 04 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/ff3a8632-6bd8-4991-b34a-48c4f5f50772">

> Figure 2: List of the 12 western musical notes and their corresponding frequencies (Note: A at 880Hz has the same pitch as A at 440Hz but is an “octave up”) []

***

# Audio Storage

In the real world, sound is a continuous analog signal.  Computers however, operate in the digital, discrete realm.  Thus, when sound is recorded, an Analog-to-Digital-Converter (ADC) is used to transform real sound into a stored signal.  ADCs use sampling rates to collect amplitude information about noise waves.  For audio, the standard commercial sampling rate is roughly 44.1 kHZ.  Every second, 44,100 samples of the sound’s amplitude are taken.  Increasing the sampling rate allows a computer to reconstruct an audio signal more accurately, though it takes more storage.  For the purposes of this article, sound will be stored discreetly and in the time domain.    

Two of the most common storage files for audio include WAV (Waveform Audio File Format) and MP3 (MPEG Audio Layer III).  In these digital formats, sound is represented as a sequence of numerical values that correspond to the amplitude of the sound wave at different points in time.  For the purposes of simplicity, the coding segment of this article will focus on .WAV files.  

***

# The Fourier Transform and Fast Fourier Transform

The Fourier transform is a mathematical operation which decomposes a signal into its constituent frequencies.  Formally, the Fourier transform is defined as:

<img width="400" alt="Screen Shot 2024-02-11 at 5 37 25 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/0b2cb7ad-5ff4-4233-bf51-43093a0792da">

<img width="300" alt="Screen Shot 2024-02-11 at 5 39 52 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/181fe735-5830-4abb-8092-9510923b3926">

> Figure 3: Mathematical Representation of the Fourier Transform

If there is an audio signal x(t) modeled in amplitude vs time, X(f) represents the frequency representation of the same signal. X(f) represents the count of frequencies 'f' present within the signal.

The Fourier transform is a process used for continuous signals. Since audio is stored discreetly on computer interfaces, one needs to use a fast Fourier transform (FFT) to determine a frequency representation of a digital signal.  The FFT is defined mathematically as:

<img width="400" alt="Screen Shot 2024-02-11 at 5 38 23 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/bc75381d-1c28-4f23-9d28-dc17976b1502">

<img width="300" alt="Screen Shot 2024-02-11 at 5 39 10 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/f09eb128-5f66-49d5-bee6-c3a6af580736">

> Figure 4: Mathematical Representation of the Fast Fourier Transform

***

# Applications of FFT and Python Coding

In sound processing, Fourier transformations are powerful tools for analysis and modulation of an audio’s frequency spectrum.  

In the above section “Understanding Sound,” this article analyzed how different notes in music correspond to particular frequencies.  Since all music is constructed on the basis of different notes, one can utilize a FFT on a discrete signal in the time domain to yield a frequency representation of an entire song.  The frequencies most common in that song (usually corresponding to a particular musical key), will be displayed with the largest bin counts on the frequency graph.   

The following code block is used to import a WAV file and graph the amplitude vs time plot of a recorded song.  

```python
#Code to visualize sound on a plot

import matplotlib.pyplot as plt
#Code for reading in our sound file. I am using a local file on my desktop for this.
import soundfile as sf # Import our soundfile dependency
data, fs = sf.read('IPAGIRL.wav') # Load a wave file called input.wav

#Here we are rrescaling our time axis to display in seconds
time = []
# Go through from 0 to the length of the data
for value in range(0, len(data)): 
    # Determine the current sample value in time
    new_time_value = value / fs
    # Add it to the resulting array   
    time.append(new_time_value)

time = [value/fs for value in range(0, len(data))]
plt.plot(time,data)
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.title("Girl from Ipanema Cover Audio File Plot")
plt.show()
```

<img width="380" alt="Screen Shot 2024-02-11 at 5 57 04 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/7a8ccffa-3d9e-4f3e-b835-f66bc0321dc6">

> Figure 5: Amplitude vs Time Plot for Recorded Song

The following code is a basic example of a FFT used to display the frequencies of this same recorded song:

```python
#Code to visualize sound on a plot

import matplotlib.pyplot as plt
import numpy as np
#Code for reading in our sound file. I am using a local file on my desktop for this.
import soundfile as sf # Import our soundfile dependency
data, fs = sf.read('IPAGIRL.wav') # Load a wave file called input.wav

#Here we are rrescaling our time axis to display in seconds
time = []
# Go through from 0 to the length of the data
for value in range(0, len(data)): 
    # Determine the current sample value in time
    new_time_value = value / fs
    # Add it to the resulting array   
    time.append(new_time_value)

time = [value/fs for value in range(0, len(data))]

fft_result = np.fft.fft(data)
frequencies = np.fft.fftfreq(len(fft_result), 1/fs)

#Creating a freq_range_mask totake a look at only the frequencies we would like to look at
freq_range_mask = (frequencies >= 0) & (frequencies <= 5000)
plt.subplot(2, 1, 2)
# Plot the magnitude spectrum (only positive frequencies)
plt.plot(frequencies[freq_range_mask], np.abs(fft_result[freq_range_mask]))

plt.xlabel("Frequency (Hz)")
plt.ylabel("Magnitude")
plt.title("FFT of Audio Signal")

plt.tight_layout()
plt.show()

#Our Findings Show that we most commonly have recorded G2,A2,F2, and A3 frequencies in our recording.  
#We can further explore this callibration by recorded single notes to reduce noise. 
```
<img width="671" alt="Screen Shot 2024-02-11 at 6 01 47 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/d6abb354-f3c6-4cb4-9aed-a97bd78ecd7a">

> Figure 6: The above figure is the FFT of the same song, illustrating that lower frequencies are more common.  

EQ or equalization is thought of as a fundamental audio processing tool for adjusting the frequency balance of audio signals.  Low frequencies correspond to bass sounds, with higher frequencies sounding more sharp (like the higher strings of a guitar or a singer hitting a ‘high note’). Adjusting an audio signal’s EQ is the equivalent to applying a low, high, or band pass filter to a signal’s frequency data.  The following python code is an example of using a FFT to create a low pass filter which can adjust the low frequencies present in a song.  

```python
import matplotlib.pyplot as plt
import numpy as np
import soundfile as sf
import sounddevice as sd

# Load a wave file
data, fs = sf.read('IPAGIRL.wav')

# Perform Fourier transform
fft_result = np.fft.fft(data)
frequencies = np.fft.fftfreq(len(fft_result), 1/fs)

# Define a cutoff frequency for the low-pass filter
cutoff_frequency = 200  # Adjust this value based on your desired cutoff frequency

# Create a frequency mask for the low-pass filter
low_pass_mask = (np.abs(frequencies) <= cutoff_frequency)

# Apply the low-pass filter to the FFT result
fft_result_low_pass = fft_result * low_pass_mask

# Take the inverse Fourier transform and extract the real part
low_pass_result = np.fft.ifft(fft_result_low_pass).real

# Normalize the audio data to ensure it is within the valid range
low_pass_result /= np.max(np.abs(low_pass_result))

# Plot the magnitude spectrum (only positive frequencies) for the original signal

plt.subplot(2, 1, 1)
plt.plot(frequencies, np.abs(fft_result))
plt.xlabel("Frequency (Hz)")
plt.ylabel("Magnitude")
plt.title("FFT of Original Audio Signal")

# Plot the magnitude spectrum for the low-pass filtered signal
plt.subplot(2, 1, 2)
plt.plot(frequencies, np.abs(fft_result_low_pass))
plt.xlabel("Frequency (Hz)")
plt.ylabel("Magnitude")
plt.title("FFT of Low-Pass Filtered Audio Signal")

plt.tight_layout()
plt.show()

# Play the low-pass filtered audio
sd.play(low_pass_result)
sd.wait()
```

<img width="445" alt="Screen Shot 2024-02-11 at 6 03 45 PM" src="https://github.com/IanCWells/AudioProjects/assets/97809757/cf6bf2ba-80f9-4009-b201-49c7573c608d">

> Figure 7: The above figure illustrates the FFT of the sample song used, with the second plot illustrating the same song having undergone low pass filtration.   

Having the correct mix of frequencies on each instrument in a song is crucial for achieving a balanced and enjoyable sound.  This article aims to explain the basics of sound processing, and how Fourier transforms play a pivotal role in shaping the overall sonic landscape of musical composition.

***

# Conclusion

Sound is a form of energy that propagates as a longitudinal wave.  In digital form, audio is stored as numerical values representing the amplitude of the sound wave at different points in time. The Fast Fourier Transform (FFT) is a computational algorithm used to efficiently compute the Discrete Fourier Transform (DFT) of a sequence of numbers. Fourier analysis is widely used in sound engineering and music production to analyze and manipulate audio signals in the frequency domain. It enables tasks such as spectral analysis, filtering, equalization, and synthesis, allowing for precise control and enhancement of sound.  Fourier analysis plays a crucial role in understanding, processing, and shaping of sound in various applications.

***

# Links and References

1. https://ptolemy.berkeley.edu/eecs20/week8/scale.html#:~:text=The%20frequencies%20440Hz%20and%20880Hz,12%20notes%20in%20every%20octave
2. https://www.cs.toronto.edu/~gpenn/csc401/soundASR.pdf
3. https://www.britannica.com/technology/sound-recording
4. https://towardsdatascience.com/understanding-audio-data-fourier-transform-fft-spectrogram-and-speech-recognition-a4072d228520#:~:text=Fourier%20Transform%20is%20a%20mathematical%20concept%20that%20can%20decompose%20a,frequency%20present%20in%20the%20signal

