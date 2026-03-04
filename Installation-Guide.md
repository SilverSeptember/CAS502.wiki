## Installation

### System Requirements
- Python 3.13
- pip
- Tkinter

Note: Tkinter is usually bundled with Python on macOS and Windows. On some Linux distros, it isn't included by default and has to be installed separately via the package manager.
Example: Ubuntu may require:
```bash
sudo apt install python3-tk
```

### Dependencies
```text
numpy==2.4.*
scipy==1.17.*
matplotlib==3.10.*
pytest==9.*
```

### Setup
```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows
pip install -r requirements.txt # Install dependencies
```
