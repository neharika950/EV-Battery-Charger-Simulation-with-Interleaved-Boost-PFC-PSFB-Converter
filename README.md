# EV-Battery-Charger-Simulation-with-Interleaved-Boost-PFC-PSFB-Converter
MATLAB/Simulink simulation of an EV battery charger using interleaved boost PFC and a phase-shifted full-bridge DC–DC converter for high efficiency and near-unity power factor.

This model shows how to build and simulate a single‑phase EV battery charger in MATLAB/Simulink using an interleaved PFC boost converter (AC–DC) plus a phase‑shifted full‑bridge DC–DC converter, including all control loops and waveforms.​

Overall circuit and objective
The simulation models a 1‑phase on‑board/off‑board EV charger that takes 230 V, 50 Hz AC, performs PFC to get a regulated 400 V DC bus, and then uses an isolated full‑bridge DC‑DC stage to charge a 48 V, 150 Ah lead‑acid battery with controlled current. The goal is unity power factor at the AC side, 400 V constant DC bus, and controlled battery charging current and voltage at the low‑voltage side.​

AC–DC PFC interleaved boost stage
The AC side uses a 325 V peak, 50 Hz AC source followed by a single‑phase diode bridge rectifier to get a rectified DC input. After the bridge, an interleaved boost converter is implemented with two inductors, two MOSFETs, two diodes, and output RC components sized with R = 0.02 Ω and C = 5600 µF to generate a 400 V DC bus. Current measurement blocks measure each inductor current (il1, il2) and input current (Iac), and the PFC controller shapes the input current to be sinusoidal and in phase with the input voltage.​

Isolated DC–DC phase‑shifted full bridge
From the 400 V DC bus, a phase‑shifted full‑bridge converter is built using four MOSFETs (H‑bridge), a high‑frequency transformer, secondary diode bridge, output filter inductor (150 µH), and an RC output filter with R = 0.02 Ω and C = 600 µF. A 48 V lead‑acid battery (150 Ah, initial SOC 50%, response time 1 s) is connected at the output, with current measurement (Ibat) and a bus selector to monitor battery voltage (Vbat).​

Control strategy and key controllers
For the PFC/boost stage, the video adds: an RMS block to sense input voltage, product/sum blocks to create reference signals, and a PI/PR‑based control structure (PID controller with Kp = 0.25, Ki = 30 plus a PR transfer function) that generates a current reference and then PWM signals (5 kHz triangular carrier with relational operator) to drive the two interleaved MOSFETs. For the DC‑DC stage, another PI loop compares battery voltage to a reference (constant 55 V) and limits the commanded current to a maximum of 37.5 A, then a MATLAB Function block converts the PI output into phase‑shifted PWM signals for the full‑bridge at 50 kHz switching frequency.​

Simulation setup and important results
The model uses a discrete fixed‑step solver with step size 
1
×
10
−
6
1×10 
−6
  s, a Powergui block set to discrete with the same sampling time, and a total simulation time of 1.5 s. At the end, the scopes show: battery voltage and current increasing during charging, bulk DC bus regulated at 400 V, and input voltage/current waveforms that are sinusoidal and in phase, demonstrating unity power factor and correct operation of the PFC front end.







INTERLEAVED BOOST CONVERTER

<img width="320" height="180" alt="image" src="https://github.com/user-attachments/assets/2e878d53-ed17-4f3e-95e1-b13c00de54bb" />

SPECS AND DESIGN - SAMPLE CALC

<img width="490" height="239" alt="image" src="https://github.com/user-attachments/assets/81db4f32-ae4f-447e-b8eb-63a925b29641" />

Controller diagram

<img width="572" height="297" alt="image" src="https://github.com/user-attachments/assets/7d372f42-4829-4374-96a5-7f2ecb141204" />










Phase shifted full bridge DC DC Converter (PSFB) 
<img width="586" height="286" alt="image" src="https://github.com/user-attachments/assets/06f7f4ad-d159-45de-90d9-0380b97ec3e7" />

SPECS AND DESIGN - SAMPLE CALC
<img width="589" height="283" alt="image" src="https://github.com/user-attachments/assets/d596d1bf-d7e8-4ff2-abb3-be2f352c6693" />

<img width="389" height="253" alt="image" src="https://github.com/user-attachments/assets/4ee9fff7-0b88-4861-84e1-d4e0feddbbd7" />
<img width="342" height="260" alt="image" src="https://github.com/user-attachments/assets/9cd3b2f3-9dcf-40a8-87d2-d6d9eae24868" />





### Credits

This work is inspired by educational demonstrations from **Tech Simulator**.  
The Simulink model presented here is a **reimplementation and extension** created for academic understanding and experimentation.





