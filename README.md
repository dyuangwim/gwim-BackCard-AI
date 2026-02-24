# GWIM BackCard AI - Quality Inspection System

**Version:** 1.0  
**Purpose:** An industrial-grade cardboard printing quality inspection tool based on Python, PyQt5, and OpenCV.

> **📖 Note:** For detailed system architecture, deployment logic, and folder structure explanations, please refer to the main documentation: **`BackCard AI.docx`**.

---

## 🛠️ Core Technology Stack

```text
┌─────────────────────────────────────────┐
│         GWIM BackCard AI (EXE)          │
├─────────────────────────────────────────┤
│ GUI Layer: PyQt5 (Cross-platform UI)    │
├─────────────────────────────────────────┤
│ Processing Layer:                       │
│  • Color Diff: colormath + OpenCV       │
│  • Pattern Match: SIFT/ORB + skimage    │
│  • Image Align: Feature Matching        │
├─────────────────────────────────────────┤
│ Data Layer: MySQL/MariaDB               │
└─────────────────────────────────────────┘

```

---

## 🚀 Quick Start for Developers

To run the source code locally or continue development, please follow these steps:

### 1. Setup Environment

Ensure you have **Python 3.10 or 3.11** installed. Open your terminal in the project root directory and install all dependencies:

```bash
pip install -r requirements.txt

```

### 2. Run the Application

Test the application locally before packaging:

```bash
python main_gui.py

```

---

## 📦 Packaging & Deployment (One-Click Build)

We have simplified the PyInstaller packaging process into a single batch script.

### Step 1: Build the EXE

Simply double-click the **`build.bat`** file in the root directory.

* The script will automatically clean up old builds, bundle all necessary dependencies (including `core`, `templates`, `samples`, etc.), and generate the executable.

### Step 2: Locate the Output

Once the script finishes, a **`dist`** folder will be generated. Inside `dist`, you will find:

1. `GWIM_BackCard_AI.exe` (The main application)
2. `_internal/` (A folder containing all Python interpreters, libraries, and packaged resource files)

### Step 3: Deploy to Server

To update the application on the production server:

1. **Delete** the old `.exe` and `_internal` folder on the server.
2. **Copy** the newly generated `.exe` and `_internal` folder from your local `dist` directory to the server.

---

## 🐛 Crash Logs & Debugging

If the `.exe` application crashes on the server, the system will automatically catch the error and generate a detailed crash log.

* **Log Location:** `_internal/reports/crash_log.txt`
* Check this file to trace the stack error without needing to run the program in console mode.

