## Installation
To install CHOMTE.SH, follow these steps:

Make sure you've updated the system
`sudo apt update -y`
`sudo apt upgrade -y`

1. Clone the repository: `git clone https://github.com/mr-rizwan-syed/chomtesh`
2. Change the directory: `cd chomtesh`
3. Switch to root user `sudo su`
4. Make the script executable: `chmod +x *.sh`
5. Run the installation script: `./install.sh`
6. Run Chomte.sh: `./chomte.sh`

![Chomtesh](https://i.imgur.com/rdFlrpD.png)

## Setup
- CHOMTE.SH allows you to customize the tool flags by editing the `flags.conf` file.
- Add API keys to subfinder ~/.config/subfinder/provider-config.yaml [Subfinder API Keys](https://github.com/projectdiscovery/subfinder#post-installation-instructions).
- Internet Deep Recon - Shodan Recon Setup (You'll need Shodan API key for Shodan Module)
   ```
   cd chomtesh
   echo 'SHODAN-API-KEY' > .token
   ```
