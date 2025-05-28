### Support Article: Connecting Your CAN‑Bus Hardware to n.Tec-5 Front‑End

⸻

Overview

This guide walks you through connecting a physical CAN‑bus interface (or using the built‑in simulator) so that n.Tec-5 Front‑End can display live sensor data from your vehicle.

⸻

What You’ll Need
	1.	CAN‑Bus Interface (e.g., USB2CAN, ValueCAN, or PEAK PCAN).
	2.	OBD‑II to CAN Cable (standard OBD‑II connector).
	3.	Host Machine with n.Tec-5 Front‑End installed and running (see Quick Start).
	4.	Drivers for your CAN interface (usually provided by the hardware vendor).

⸻

Step‑by‑Step Connection
	1.	Install CAN Interface Drivers
	•	Download and install the official drivers from your hardware vendor’s website.
	•	Reboot if prompted.
	2.	Physically Plug In
	•	Connect the CAN interface’s USB end to your computer.
	•	Plug the OBD‑II connector into your vehicle’s diagnostic port (usually under the dashboard).
	3.	Verify Interface Detection
	•	On Windows, open Device Manager → “Network adapters” or “Ports (COM & LPT)” → look for your device.
	•	On Linux/macOS, open a terminal and run:

ip link show                # or
ifconfig -a

You should see a new interface (e.g., can0, slcan0, or similar).

	4.	Configure CAN Interface (Linux example)

sudo ip link set can0 up type can bitrate 500000
sudo ifconfig can0 up

(Adjust bitrate to match your vehicle’s CAN bus speed, typically 500 kbps.)

	5.	Edit n.Tec-5 Config (Optional)
	•	If you need custom settings, open config/sensor_mapping.yaml (or similar) in the project directory.
	•	Set the interface name:

can_interface: can0
bus_speed: 500000
use_simulator: false


	6.	Start/Restart the Front‑End
	•	If you used the Quick Start script, stop it (Ctrl +C) and rerun:

./quick_start.sh


	•	Or manually restart your Python server:

python app.py


	7.	Verify Live Data
	•	Open your browser to http://localhost:5000.
	•	On the Dashboard or Real‑Time View page, you should see live sensor readings (RPM, temperature, voltage, etc.).

⸻

Troubleshooting
	•	No Interface Detected:
• Ensure drivers are correctly installed and USB cable is functional.
	•	“can0” Not Found:
• Run sudo modprobe can and sudo modprobe slcan (for USB‑to‑serial CAN adapters).
	•	No Data in Dashboard:
• Confirm use_simulator is set to false in your YAML config.
• Check the vehicle’s ignition is on (some ECUs only broadcast when the engine is running).
	•	Bitrate Mismatch Errors:
• Verify your adapter’s bus speed matches your vehicle’s CAN bus (commonly 500 kbps or 250 kbps).

⸻

Still having trouble?
Open a new issue on our GitHub repo:
https://github.com/MykeHaunt/n.Tec-5—FRONT-END/issues/new

—we’re here to help!