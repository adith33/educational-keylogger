# Educational Python Keylogger for Security Analysis

This project is a Python-based keylogger developed for educational purposes. It is designed to help users understand the mechanics of how spyware operates, specifically focusing on keystroke capture and data exfiltration techniques.

---
## ⚠️ Ethical Disclaimer
This tool is intended for academic and security research purposes only. **Using this software on any computer you do not own or have explicit permission to monitor is illegal and unethical.** The author is not responsible for any misuse of this program.

---

## ✨ Features
* **Keystroke Logging:** Captures both alphanumeric and special keys (e.g., Shift, Ctrl, Space).
* **Stealth Operation:** Runs silently in the background without a visible console window (once configured).
* **Data Exfiltration:** Periodically sends the captured logs to a specified email address.
* **Timed Reporting:** Uses threading to send reports at a configurable interval without interrupting the logging process.
* **Clean Stop:** The listener can be stopped cleanly (for testing purposes).

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3
* **Core Libraries:**
    * `pynput`: For listening to and capturing keyboard events.
    * `smtplib`: For handling the email sending process (part of Python's standard library).
    * `threading`: For running the periodic reporting function without blocking the main program.

## ⚙️ Setup and Usage

Follow these steps to get the project running on your local machine for development and testing.

### Prerequisites
* Python 3.x installed on your system.
* A Gmail account with an **App Password** generated for sending emails. (Using your main password will not work if 2FA is enabled).

### Installation & Configuration

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/](https://github.com/)adith33/educational-keylogger.git
    cd educational-keylogger
    ```

2.  **Install the required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure the script:**
    Open the `keylogger.py` file and update the following configuration variables at the top of the file with your own credentials:
    ```python
    REPORT_INTERVAL = 60  # Or any other interval in seconds
    EMAIL_ADDRESS = "your_email@gmail.com"
    APP_PASSWORD = "your_16_digit_app_password"
    RECIPIENT_EMAIL = "recipient_email@gmail.com"
    ```

### Running the Script
To start the keylogger, run the following command in your terminal:
```bash
python keylogger.py