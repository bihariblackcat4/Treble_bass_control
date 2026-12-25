# Audio Bass and Treble Control

An analog audio tone-control project built around the **IC 741 operational amplifier**. The circuit uses an input buffer followed by an active **Baxandall-type bass and treble control stage**, allowing low- and high-frequency components of an audio signal to be adjusted independently.

> Academic project: Analog Circuits Lab (EC3003), IIITDM Kancheepuram — EC 2024 Batch Project Component. The project report lists the submission date as 12 November 2026.

## Project overview

The input audio signal first passes through a voltage-follower buffer. The buffered signal then enters the active tone-control network. Two 100 kΩ linear potentiometers control the bass and treble response. The circuit was tested on a breadboard and then transferred to a general-purpose PCB.

### Main features

- Independent bass and treble adjustment
- IC 741 op-amp stages
- Dual supply: ±12 V DC
- Audio-frequency evaluation from 20 Hz to 20 kHz
- Breadboard testing followed by PCB implementation
- Frequency-response observations for minimum, midpoint and maximum control settings

## Circuit diagram

![Circuit diagram](assets/circuit-diagram.png)

The first op-amp stage is configured as an input buffer. The second stage implements the active tone-control network.

## Hardware and components

| Component | Value / specification |
|---|---|
| Op-amp | IC 741 (2) |
| R1, R2, R3 | 10 kΩ |
| R5, R6 | 100 kΩ |
| VR1 (bass) | 100 kΩ linear potentiometer |
| VR2 (treble) | 100 kΩ linear potentiometer |
| C1, C2 | 47 nF |
| C3, C4 | 4.7 nF |
| C5 | 1 µF |
| C6 | 10 µF |
| Supply | Dual ±12 V DC |

![IC 741 pinout](assets/ic741-pinout.png)

## Design calculations

The report gives the following design values and theoretical results:

- **Mid-band gain:** approximately -1 (unity magnitude), corresponding to 0 dB with 180° phase inversion.
- **Bass adjustment:** approximately ±21 dB.
- **Bass shelf transition:** approximately 34 Hz to 340 Hz.
- **Treble adjustment:** expected to become significant above approximately 2 kHz; the report gives approximately ±7 dB at 3 kHz and ±17 dB at 10 kHz.
- **Input coupling cutoff:** approximately 1.59 Hz.
- **Output coupling cutoff:** approximately 0.159 Hz.

The bass turnover calculations in the report use:

\[
f_L = \frac{1}{2\pi R_{VR1}C_1},\qquad
f_H = \frac{1}{2\pi R_1C_1}
\]

The coupling-network cutoff calculation is:

\[
f_c = \frac{1}{2\pi RC}
\]

## Experimental observations

The report records measurements with a 1 Vpp input while sweeping 20 Hz–20 kHz. Bass and treble controls were varied separately, with the other control held at its midpoint.

### Bass response

![Bass frequency response](assets/bass-frequency-response.png)

The recorded bass response shows the largest change at low frequencies, approaching the midpoint response as frequency increases.

### Treble response

![Treble frequency response](assets/treble-frequency-response.png)

The recorded treble response shows increasing boost or attenuation at higher frequencies.

### Hardware testing

Breadboard and oscilloscope observations from the project report:

![Breadboard implementation](assets/breadboard-implementation.jpeg)

![Oscilloscope waveform observation](assets/oscilloscope-waveforms-1.jpeg)

![Oscilloscope waveform observation](assets/oscilloscope-waveforms-2.jpeg)

![FFT observation](assets/fft-observation.png)

## Repository structure

```text
Audio-Bass-Treble-Control/
├── assets/
│   ├── circuit-diagram.png
│   ├── ic741-pinout.png
│   ├── bass-frequency-response.png
│   ├── treble-frequency-response.png
│   ├── breadboard-implementation.jpeg
│   └── ...
├── docs/
│   └── analog-circuits-lab-report.docx
└── README.md
```

## How to reproduce / test

1. Assemble the circuit according to the circuit diagram and component table.
2. Use a correctly wired dual ±12 V supply for the IC 741 stages.
3. Apply a sinusoidal input from a function generator.
4. Observe input and output waveforms using an oscilloscope.
5. Sweep the input frequency across the audio range (20 Hz–20 kHz).
6. Record the response at minimum, midpoint and maximum settings of each potentiometer, varying one control at a time.
7. Verify the circuit on a breadboard before transferring it to a general-purpose PCB.

**Safety / lab note:** Check the IC pin connections and supply polarity before powering the circuit. Keep the input level and output loading within the practical limits of the IC 741 and the lab equipment.

## Project documentation

The original lab report is available in [`docs/analog-circuits-lab-report.docx`](docs/analog-circuits-lab-report.docx).

## Credits

Group project by:
- Indrala Rajavardhan
- Anushree Chandra
- Siddhant Gupta

IIITDM Kancheepuram — B.Tech, Electronics and Communication Engineering.

---

*This repository documents the hardware project and its reported measurements. No simulation files or standalone source-code files were included in the supplied project report.*
