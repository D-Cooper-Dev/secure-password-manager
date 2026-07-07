# Secure CLI Password Manager

A lightweight, secure Command-Line Interface (CLI) password manager built in Python. This utility allows users to safely generate, store, and retrieve website credentials. It enforces a zero-knowledge architecture, meaning data is encrypted at rest and plain-text passwords never touch the local disk.

## 🔒 Security Features
* **Symmetric Encryption:** Utilizes the industry-standard `cryptography` library implementing Fernet (AES-128 in CBC mode with HMAC authentication).
* **Zero-Knowledge Storage:** Credentials are fully encrypted before writing to disk; data can only be decrypted using the locally generated master key.
* **Shoulder-Surfing Prevention:** Integrates Python's native `getpass` module to securely mask user inputs within the terminal.

## 🛠️ Tech Stack & Configuration
* **Language:** Python 3.10+
* **Core Libraries:** `cryptography`, `getpass` (built-in), `json` (built-in)
* **Testing:** pytest

## 📁 Repository Structure
```text
├── src/
│   ├── __init__.py
│   ├── main.py          # Command-line interface and menu loops
│   ├── crypto.py        # Encryption and key generation logic
│   └── storage.py       # File I/O for handling encrypted JSON data
├── tests/
│   └── test_crypto.py   # Automated unit tests for security protocols
├── .gitignore           # Prevents keys and local databases from being tracked
├── requirements.txt     # Third-party dependencies
└── README.md
```

## ⚙️ Setup and Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd secure-password-manager
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 How to Run the Tool
To launch the interactive command-line interface, run:
```bash
python src/main.py
```

## 🧪 Security & Verification Testing
To ensure the encryption and decryption logic passes validation:
```bash
pytest
```
