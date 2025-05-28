
# n.Tec-5 Web Front-End – Frequently Asked Questions

## Introduction to the Project
**What is n.Tec-5 Web Front-End?**
n.Tec Web is an **AI-driven automotive tuning interface** that provides an interactive, web-based front end for monitoring and controlling a vehicle’s performance system. The front end delivers a real-time user interface for data visualization, diagnostics, and tuning adjustments.

As described in the project overview, n.Tec Web “integrates real-time sensor data, advanced machine learning decision-making, and interactive front-end controls.” In practice, this means the interface connects (via WebSocket or REST APIs) to the n.Tec back end, displaying things like temperature and speed, and allowing both automatic (AI-driven) and manual tuning of engine parameters.

The front-end is a **modular** part of the overall n.Tec-5 system – it focuses on the user interface, while the back end handles the core algorithms and AI models.

*For example*, the README notes that n.Tec Web is “an AI-driven auto tuning system that integrates real sensor data, advanced AI decision-making, and an interactive web front end.” Key features include: real sensor integration (reading from a CAN bus or simulation), TensorFlow-based AI tuning, live updates on the interface, and saving calibration parameters in YAML files.

Put simply, n.Tec-5 Front-End is the *graphical interface* to the n.Tec auto-tuning system, giving users an intuitive way to see what’s happening in the car and adjust settings.

## System Requirements
**What software and hardware do I need?**
To run the n.Tec Web front end, you will need a modern computer with the following:

- **Operating System:** Any OS that supports Python and a Bash shell (Linux or macOS are typical). On Windows, you may need to use Git Bash, Cygwin, or WSL.
- **Python 3:** Install Python 3.7 or newer (Python 3.8+ recommended).
- **Web Browser:** Chrome, Firefox, Edge, or Safari.
- **Development Tools:** Git, text editor or IDE (e.g., VS Code).
- **Dependencies:** Installed via provided scripts.
- **Optional Hardware:** CAN-bus interface or simulated inputs.

## How to Set Up the Development Environment
Follow these steps:

1. **Install Python 3:** Download from [python.org](https://python.org).
2. **Install Git:** From [git-scm.com](https://git-scm.com).
3. **Open Terminal:** Use Git Bash or WSL on Windows.
4. **Clone the Repository:**
```bash
git clone https://github.com/MykeHaunt/n.Tec-5---FRONT-END.git
cd n.Tec-5---FRONT-END
```
5. **Create Virtual Environment (optional):**
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```
6. **Install Dependencies:**
```bash
chmod +x quick_start.sh
./quick_start.sh
```
7. **Manual Install (if needed):**
```bash
pip install -r requirements.txt
```
8. **Launch in Browser:** Typically `http://localhost:5000`.

## Step-by-Step Installation Instructions
See above for full setup and launch steps.

## Explanation of Key Project Files and Folders
- `NTec_Web/` – Main application logic.
- `.github/` – GitHub workflow files.
- `README.md` – Project overview.
- `LICENSE` – MIT License.
- `quick_start.sh` – Setup script.
- `requirements.txt` – Python dependencies.
- `package.json` – JS dependencies (if used).
- `NTec Combined Documentation.dg` – Diagrams.
- `tests/` – Automated tests (if available).

## Running the Project Locally
Start the development server:

- **Quick Start Script:**
```bash
./quick_start.sh
```
- **Manual Launch:**
```bash
python app.py  # Or the main entry-point file
```

## Common Issues and Troubleshooting Tips
- **Permission Errors:** Use `chmod +x`.
- **Missing Tools:** Install Python, pip, git.
- **Windows Issues:** Use Git Bash or WSL.
- **Dependency Failures:** Upgrade pip or install missing libs.
- **Port Conflicts:** Change port in script/config.
- **No Sensor Data:** Ensure backend/simulator is running.

## How to Contribute
1. **Fork and Clone.**
2. **Create a Feature Branch.**
3. **Edit Files and Test.**
4. **Commit and Push.**
5. **Open Pull Request.**
6. **Make Revisions if Requested.**

## Contact / Support Information
- Use [GitHub Issues](https://github.com/MykeHaunt/n.Tec-5---FRONT-END/issues).
- Fork the repo to contribute.
- Refer to project README for updates and support.
