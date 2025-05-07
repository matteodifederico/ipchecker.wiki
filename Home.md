# IPChecker Tool

**IPChecker** is a command-line tool that provides detailed information about an IP address, including its geographic location, related network information, and security threat analysis. It performs the following tasks:

- **IP Lookup**: Retrieves detailed information about the IP address, including country, region, city, postal code, latitude, longitude, timezone, and more.
- **OTX (AlienVault) Threat Feed**: Checks for any known security threats related to the IP address through the AlienVault OTX platform.
- **VirusTotal Security Analysis**: Queries VirusTotal to analyze the IP address for any malicious activity reported by security engines.

### Features:
- IP address geolocation lookup (country, city, etc.)
- ASN, ISP, and network-related information
- Security threat analysis using AlienVault OTX and VirusTotal
- Clean and user-friendly CLI output using `tabulate` for formatted tables
- Cross-platform support for Windows, macOS, and Linux

### Prerequisites:
- OTX API Key: Obtain a key from [AlienVault OTX](https://otx.alienvault.com/).
- VirusTotal API Key: Obtain a key from [VirusTotal](https://www.virustotal.com/).

### Setup Instructions:
1. Clone this repository to your local machine.
2. Install dependencies with:
`pip install -r requirements.txt`
3. Set up the required API keys as environment variables:
- `IPCHECKER_OTX_API_KEY` for OTX
- `IPCHECKER_VIRUSTOTAL_API_KEY` for VirusTotal
4. Run the tool using the following command:
`python ipchecker.py <IP_ADDRESS>` or using executable file with `.\dist\ipchecker.exe <IP_ADDRESS>` on Windows or `dist\ipchecker <IP_ADDRESS>` on Linux and MacOs