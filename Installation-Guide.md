## Installation

### System Requirements
- Python 3.13 or later
- pip (comes bundled with Python)
- Tkinter (Python's built-in GUI toolkit)

Tkinter is usually included with Python on macOS and Windows. On some Linux distros it isn't bundled by default and needs to be installed separately.

For example with Ubuntu:
```bash
sudo apt install python3-tk
```

You can verify Tkinter is available by running:
```bash
python3 -c "import tkinter; print('Tkinter is working')"
```

If that prints "Tkinter is working" you're set. If it throws an error, install it using one of the commands above.

### Dependencies
The project depends on four Python packages, version-pinned for reproducibility:
```text
numpy==2.4.*       # numerical arrays and math
scipy==1.17.*      # ODE solver for the epidemic models
matplotlib==3.10.* # plotting library used by the GUI
pytest==9.*        # test framework
```

### Setup

1. Clone the repository:
```bash
git clone https://github.com/SilverSeptember/CAS502.git
cd CAS502
```

2. Create a virtual environment. This keeps the project's dependencies
   isolated from your system Python so they don't conflict with other
   projects:
```bash
python3 -m venv venv
```

3. Activate the virtual environment:
```bash
source venv/bin/activate        # macOS / Linux
```
On Windows:
```bash
venv\Scripts\activate
```
You should see `(venv)` appear at the start of your terminal prompt, which confirms the virtual environment is active.

4. Install the dependencies:
```bash
pip install -r requirements.txt
```

5. Verify the installation by running the test suite:
```bash
python3 -m pytest -v
```
If all tests pass, everything is installed correctly and the software is ready to use.