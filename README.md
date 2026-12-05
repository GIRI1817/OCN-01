# EXPERIMENT 1: MEASUREMENT OF FIBER OPTIC LOSS - SIMULATION

## AIM
To measure propagation loss and bending losses for two different wavelengths in plastic optical fiber using Python simulation.

---

## SOFTWARE REQUIRED
- Python 3.x
- Python IDE


## PROCEDURE

1.Import the required Python libraries, namely NumPy, Pandas, and Matplotlib, for calculations, tabulation, and plotting graphs.

2.Define the fiber lengths, input and output amplitudes, and bending diameters with their corresponding input and output amplitudes.

3.Calculate propagation loss for different fiber lengths using the input and output amplitudes.

4.Calculate bending loss for different bending diameters using the corresponding input and output amplitudes.

5.Display the calculated propagation and bending losses in tabular form using Pandas DataFrames.

6.Generate sinusoidal waveforms to compare input and output signals for different fiber lengths and bending diameters.

7.Plot the graphs with appropriate titles, axis labels, legends, and grid lines, and observe the variation in optical signal loss.

## PROGRAM

```

import matplotlib.pyplot as plt

# Data for Propagation Loss
prop_length = [1, 2, 3, 4]
prop_out_amp = [1.80, 1.65, 1.50, 1.35]

# Data for Bending Loss
bend_diameter = [5, 4, 3, 2]
bend_out_amp = [1.70, 1.55, 1.20, 0.85]

# Plotting the Graphs
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

# Graph 1: Propagation Loss
ax1.plot(prop_length, prop_out_amp, marker='o', color='blue')
ax1.set_title("Propagation Loss")
ax1.set_xlabel("Fiber Length (m)")
ax1.set_ylabel("Output Amplitude (V)")
ax1.grid(True)

# Graph 2: Bending Loss
ax2.plot(bend_diameter, bend_out_amp, marker='s', color='red')
ax2.set_title("Bending Loss")
ax2.set_xlabel("Bending Diameter (cm)")
ax2.set_ylabel("Output Amplitude (V)")
ax2.invert_xaxis() # Inverted so the graph reads left-to-right as you reduce the diameter
ax2.grid(True)

plt.tight_layout()
plt.show()
```

## OBSERVATION

### Propagation Loss
<img width="876" height="1280" alt="image" src="https://github.com/user-attachments/assets/0266752c-ec78-4a43-bbd7-00b4c249f13e" />
<img width="1189" height="490" alt="image" src="https://github.com/user-attachments/assets/d944b6d3-4787-4570-bbb5-13d2d569c639" />



### Bending Loss
<img width="884" height="1280" alt="image" src="https://github.com/user-attachments/assets/b02bd238-dc0e-41c5-9308-b2ba9c2871e9" />
<img width="1189" height="490" alt="image" src="https://github.com/user-attachments/assets/30f7eca8-054e-417f-b5c2-45775a5e50dd" />


---

## RESULT
- Propagation loss and bending losses for **660nm** and **950nm** wavelengths were measured.  
- Attenuation values compared and bending loss characteristics plotted.  
