This wiki is a how-to guide for making frequency response calculation. It is an extension of the description communicated in the pull request (PR) and it might be of interest to first look at the [PR](https://github.com/espotek-org/Labrador/pull/272).

Interface wise, it is located under the oscilloscope tab, next to _Frequency Spectrum_.

![Screenshot from 2025-03-23 20-59-13](https://github.com/user-attachments/assets/459a58a7-fe22-42e3-8d2a-b4670fd2d36d)

There are multiple reasons to calculate the frequency response of a circuit-under-test (CUT). These are
- knowing the type of the system (low-pass, high-pass, band-pass, ...)
- knowing the linear range of the system
- calculating the time constant in RC circuits
- and others

When calculating a frequency response, we need
1. an input source to excite the circuit-under-test (CUT) with sinusoidal waveform of varying frequencies, and
2. two output measurements for capturing the excitation and response waveforms

Espotek/Labrador happens to include both a signal generator and oscilloscopes under the same board and we will use _Signal Gen CH1_ for exciting the CUT and _Oscilloscope CH1/CH2_ for capturing both excitation and response waveforms.

Here is an example circuit-under-test (CUT) for measuring the frequency response of an RC circuit.

<img src="https://github.com/user-attachments/assets/f652c7f9-edd6-4af3-acef-b193bed2de66" width="50%" height="50%">

## Frequency response calculation steps

The frequency response calculation is an automatic process and it starts plotting the response over the default frequency range, step, and plot type. Update the input controls in order to specify your preferred frequency response plot.

1. With in the given input frequency range, _Signal Gen CH1_ selects a frequency to excite the CUT and captures 1 cycle of excitation and response waveforms

<img src="https://github.com/user-attachments/assets/4a4dc20a-6861-4d9a-b8a0-136217efb478">


2. using least squares regression, it fits a sinusoidal to captured waveforms

<img src="https://github.com/user-attachments/assets/d2f35e1f-1833-4eeb-867e-72926ee59a80" width="50%" height="50%">

_Excitation fitting_: F1(t) = 1.5*sin(2π*1000*t + θ)

_Response fitting_: F2(t) = 1.25*sin(2π*1000*t + θ - 0.628)

3. Then after, it calculates gain(dB) and phase response (degree)

<img src="https://github.com/user-attachments/assets/743301d5-701d-4252-8dfe-ab7fd85edd02" width="50%" height="50%">

_Gain(dB)_: 20 * log10(1.25/1.5) = −1.5836

_Phase (degree)_ = -0.628 * 180.0/π = -36

4. After that, it plots the frequency response (gain or phase)

<img src="https://github.com/user-attachments/assets/6125901b-ada1-4395-89cd-40b494030928" width="50%" height="50%">
<img src="https://github.com/user-attachments/assets/700e6083-0cdd-4a51-9b55-b3aa028aa352" width="50%" height="50%">

5. Finally, it updates the next frequency value on _Signal Gen CH1_ and restarts the process


## Special note

Since the frequency response calculation relies on least square regression, it is imperative the residual errors are within bound.  If that is not the case, the re-constructed waveform is not representative of the captured waveform.  Fits are conducted on successive segments of the waveform as it is read in.  If the residual errors are not within bound for a given segment, the fit result is simply discarded.  The "Status" indicator in the lower-left of the display shows a red X when the most recent fit was unsuccessful.

It is also possible the residual error gets very large due to a lower input voltage. Thus increasing the input voltage will increase the response voltage and might help to plot the response over a wide frequency range. (Watch-out the input voltage from exceeding the _power supply unit (PSU)_, else the input gets clipped)


