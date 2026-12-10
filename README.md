# Send Spoof WhatsApp SMS using Kali linux 

apt update

apt install python3

sudo apt install python3-pip

install git

python3 -m pip install requests

if Not working above Command for Python Environment Externally manage so try to run this command

python3 pip install requests --break-system-packages


git clone https://github.com/SACHINSIROHI47/WhatsApp-SMS-Spoof.git

cd WhatsApp-SMS-Spoof

python3 spam.py

select = 4- Tokopedia
Mode=1
Phone No= +919457.......
Delay=1

Mobile No should be in this format

+91..............

# Spam Script for Bangladeshi Mobile Numbers

This script sends spam messages to various services, including Kitabisa, Tokopedia, PHD, Balaji, and TokoTalk. It provides different modes for sending spam, such as single number, multiple numbers, loading numbers from a file, and selecting numbers from contacts.

## Features

- Send spam messages to multiple services.
- Choose from different modes: single number, multiple numbers, load from file, select from contacts.
- Select the type of spam: Kitabisa, Tokopedia, PHD, Balaji, TokoTalk, or all.

## Requirements

- Python 3.x
- `requests` library

## Installation

### Windows

1. **Install Python**:
   - Download and install Python from the official website: https://www.python.org/downloads/

2. **Install Required Libraries**:
   - Open Command Prompt and install the `requests` library using pip:
     ```bash
     pip install requests
     ```

### Kali Linux

1. **Open Terminal**:
   - Open the terminal in Kali Linux.

2. **Install Required Libraries**:
   - Ensure the `requests` library is installed. You can install it using pip:
     ```bash
     pip install requests
     ```

## Usage

1. **Save the Script**:
   - Save the script to a file, for example, `spam_script.py`.

2. **Run the Script**:
   - **Windows**:
     - Open Command Prompt, navigate to the directory containing the script, and run:
       ```bash
       python spam_script.py
       ```
   - **Kali Linux**:
     - Navigate to the directory containing the script and run:
       ```bash
       python3 spam_script.py
       ```

## Additional Notes

- **Permissions**: Ensure the script has the necessary permissions to read files and make network requests.
- **File Paths**: Verify that the `ua.txt` file exists in the same directory as the script.
- **Network Issues**: Check your internet connection and ensure there are no network restrictions blocking the requests.
- **Error Handling**: The script includes error handling to capture and display specific errors, which can help in troubleshooting any issues.

## API Endpoints

1. **Kitabisa**:
   - **Endpoint**: `https://core.ktbs.io/v2/user/registration/otp/{phone_number}`
   - **Method**: GET
   - **Description**: Sends an OTP to the specified phone number.

2. **Tokopedia**:
   - **Endpoint**: `https://accounts.tokopedia.com/otp/c/page?otp_type=116&msisdn={phone_number}&ld=https%3A%2F%2Faccounts.tokopedia.com%2Fregister%3Ftype%3Dphone%26phone%3D{}%26status%3DeyJrIjp0cnVlLCJtIjp0cnVlLCJzIjpmYWxzZSwiYm90IjpmYWxzZSwiZ2MiOmZhbHNlfQ%253D%253D`
   - **Method**: GET
   - **Description**: Retrieves the OTP page for the specified phone number.
   - **Endpoint**: `https://accounts.tokopedia.com/otp/c/ajax/request-wa`
   - **Method**: POST
   - **Description**: Sends the OTP to the specified phone number.

3. **PHD**:
   - **Endpoint**: `https://www.phd.co.id/en/users/sendOTP`
   - **Method**: POST
   - **Description**: Sends an OTP to the specified phone number.

4. **Balaji**:
   - **Endpoint**: `https://api.cloud.altbalaji.com/accounts/mobile/verify?domain=ID`
   - **Method**: POST
   - **Description**: Verifies the phone number and sends an OTP.

5. **TokoTalk**:
   - **Endpoint**: `https://api.tokotalk.com/v1/no_auth/verifications`
   - **Method**: POST
   - **Description**: Sends an OTP to the specified phone number.

By following these steps, you can test the script in either a Windows environment or a Kali Linux terminal.
