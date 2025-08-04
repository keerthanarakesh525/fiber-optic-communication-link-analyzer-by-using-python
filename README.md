# fiber-optic-communication-link-analyzer-by-using-python
A python based tool to analyze and evaluate of performance of fiber optics communications link
# Fiber Optic Communication Link Analyzer using Python

import math

# Input parameters
P_tx_dBm = float(input("Enter Transmitter Power (dBm): "))
fiber_length_km = float(input("Enter Fiber Length (km): "))
fiber_loss_dB_per_km = float(input("Enter Fiber Loss (dB/km): "))
connector_loss_dB = float(input("Enter Connector Loss (dB): "))
splice_loss_dB = float(input("Enter Splice Loss (dB): "))
receiver_sensitivity_dBm = float(input("Enter Receiver Sensitivity (dBm): "))
dispersion_ps_nm_km = float(input("Enter Dispersion (ps/nm/km): "))
wavelength_nm = float(input("Enter Wavelength (nm): "))
bit_rate_Gbps = float(input("Enter Bit Rate (Gbps): "))

# Link budget calculation
total_fiber_loss = fiber_length_km * fiber_loss_dB_per_km
total_loss = total_fiber_loss + connector_loss_dB + splice_loss_dB
P_rx_dBm = P_tx_dBm - total_loss

# Power margin
power_margin = P_rx_dBm - receiver_sensitivity_dBm

# Dispersion penalty calculation
dispersion_total = dispersion_ps_nm_km * fiber_length_km
bit_time_ps = 1 / (bit_rate_Gbps * 1e9) * 1e12  # in ps

# Display results
print
