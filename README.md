# SecureSafe: Self-Destructing Encrypted Messenger with Sender MFA

SecureSafe is a Python-based desktop application that provides a secure way to exchange sensitive information. It encrypts files, implements a self-destruction mechanism for viewed secrets, and uses Multi-Factor Authentication (MFA) via facial recognition for senders to authorize the encryption of files.

## Features

*   **Strong Encryption:** Utilizes `scrypt` for robust key derivation and `AESGCM` (Authenticated Encryption with Associated Data) for highly secure encryption of secret files.
*   **Sender MFA (Facial Recognition):** Before encrypting a secret, the sender must authenticate using a pre-enrolled face ID and a master password, ensuring only authorized individuals can send secrets.
*   **Self-Destructing Secrets:** Decrypted files are temporarily made available and automatically deleted after a fixed time (120 seconds by default), preventing prolonged exposure.
*   **One-Time View/Send Policy:**
    *   **Sender:** A file, once encrypted and marked as "destroyed" in the `destruction_log.txt`, cannot be re-sent.
    *   **Receiver:** A received secret, once viewed, is logged in `received_secrets_log.txt` and cannot be opened again.
*   **Intuitive GUI:** A simple and easy-to-use graphical interface built with `tkinter` for selecting files, encrypting, decrypting, and enrolling face IDs.
*   **Logging:** Maintains logs for sent/destroyed files and received/viewed files for auditing and enforcing the one-time policy.

## How It Works

### Sender Workflow

1.  **Enroll Face ID:** The sender first enrolls their face ID by looking into the camera and setting a master password. This encrypted face encoding is stored locally (`face_encoding.dat`).
2.  **Select File:** The sender selects the file they wish to encrypt.
3.  **Authorize & Encrypt:** To encrypt, the sender must successfully pass facial recognition and enter their master password. Once authorized, the original file is encrypted (e.g., `document.txt` becomes `document.txt.sdd`) and marked as "destroyed" in `destruction_log.txt`. The original file remains on the sender's system but cannot be used for subsequent encryption operations.

### Receiver Workflow

1.  **Receive Encrypted File:** The receiver obtains the `.sdd` encrypted file.
2.  **Select Encrypted File:** The receiver selects the `.sdd` file in the application.
3.  **Enter Shared Password:** The receiver enters the shared password used by the sender during encryption.
4.  **View & Self-Destruct:** Upon successful decryption, the secret is temporarily revealed (opened in its default application) and a 120-second countdown begins. The file is also logged in `received_secrets_log.txt`. After the timer expires, or if the application is closed, the temporary decrypted file is permanently deleted. If the receiver attempts to open the same file again, access will be denied.

## Installation

To set up SecureSafe, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/SecureSafe_Final.git
    cd SecureSafe_Final
    ```
    *(Note: Replace `your-username` with your actual GitHub username)*

2.  **Create a Virtual Environment (Recommended):**
    ```bash
    python -m venv venv
    ```

3.  **Activate the Virtual Environment:**
    *   **Windows:**
        ```bash
        .\venv\Scripts\activate
        ```
    *   **macOS/Linux:**
        ```bash
        source venv/bin/activate
        ```

4.  **Install Dependencies:**
    SecureSafe relies on several Python libraries, including `dlib` and `face_recognition`, which might require specific system dependencies (like CMake, Boost, and OpenCV).

    **For Windows:**
    Ensure you have Visual C++ build tools installed (often included with Visual Studio Community Edition).
    ```bash
    pip install scrypt cryptography opencv-python numpy dlib face-recognition tkinter
    ```
    *(Note: `tkinter` is usually included with Python installations but is listed for completeness.)*

    **For macOS/Linux:**
    You might need to install development libraries for dlib and OpenCV.
    ```bash
    # Example for Ubuntu/Debian
    sudo apt-get update
    sudo apt-get install cmake build-essential libopenblas-dev liblapack-dev libjpeg-dev zlib1g-dev python3-tk

    # Example for Fedora
    sudo dnf install cmake make automake gcc gcc-c++ libjpeg-turbo-devel zlib-devel python3-tkinter

    # Then install python packages
    pip install scrypt cryptography opencv-python numpy dlib face-recognition
    ```

## Usage

1.  **Run the Application:**
    Activate your virtual environment (if you haven't already) and run the main script:
    ```bash
    python SecureSafe_Final/secure_safe_app.py
    ```

2.  **Enroll Face ID (Sender Only):**
    Click the "Enroll Face ID (Sender Only)" button. Follow the prompts to create your master password and capture your face.

3.  **Encrypt a Secret (Sender):**
    *   Click "Select File" and choose the file you want to encrypt.
    *   Click "Encrypt Secret". You will be prompted for your master password and facial verification.
    *   An encrypted `.sdd` file will be created in the same directory as the original file.

4.  **Read a Secret (Receiver):**
    *   Click "Select File" and choose the `.sdd` encrypted file.
    *   Click "Read Secret". You will be prompted for the shared password.
    *   If successful, the secret will open, a timer will start, and the file will self-destruct after 120 seconds.

## Project Structure

```
.
├── SecureSafe_Final/
│   ├── destruction_log.txt          # Log of files marked as 'destroyed' by sender
│   ├── face_encoding.dat            # Encrypted facial encoding for sender MFA
│   ├── received_secrets_log.txt     # Log of files viewed by receiver
│   └── secure_safe_app.py           # Main application script
├── .git/                            # Git repository information
└── venv/                            # Python virtual environment
    └── ...
```

## Contributing

Contributions are welcome! Please feel free to fork the repository, make changes, and submit pull requests.


---
**Disclaimer:** This application is for educational purposes and demonstrates concepts of secure messaging and MFA. It should not be used for highly sensitive production environments without thorough security audits and professional review.

A project by MuthuPriyaNandhini and Anudeep R Gayakwad
