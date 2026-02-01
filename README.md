# 🔴 Advanced Reverse Shell C2 Framework

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![License](https://img.shields.io/badge/license-Educational-red.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey.svg)

**Professional Command & Control (C2) framework for authorized penetration testing and security research.**

---

## ⚠️ LEGAL DISCLAIMER

```
╔══════════════════════════════════════════════════════════════════════╗
║                         ⚠️  CRITICAL WARNING ⚠️                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  This tool is designed EXCLUSIVELY for:                             ║
║    ✓ Authorized penetration testing with written permission         ║
║    ✓ Security research in isolated lab environments                 ║
║    ✓ Educational purposes in controlled settings                    ║
║                                                                      ║
║  UNAUTHORIZED ACCESS TO COMPUTER SYSTEMS IS ILLEGAL                  ║
║                                                                      ║
║  By using this software, you agree that:                             ║
║    • You have explicit authorization from system owners              ║
║    • You understand applicable laws (CFAA, Computer Misuse Act, etc)║
║    • You accept full legal responsibility for your actions           ║
║    • The author assumes NO liability for misuse                      ║
║                                                                      ║
║  Violation of these terms may result in:                             ║
║    ⚖️  Criminal prosecution                                          ║
║    💰 Civil penalties and fines                                      ║
║    🚫 Imprisonment                                                   ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## 📋 Features

### C2 Server Capabilities
- ✅ **Multi-Client Management** - Control multiple compromised hosts simultaneously
- 🔐 **AES-256 Encryption** - All communication encrypted end-to-end
- 🎯 **Interactive Shell** - Full command execution on remote systems
- 📁 **File Transfer** - Bidirectional file upload/download
- 📊 **Session Management** - Track and manage active connections
- 🎨 **Color-Coded Interface** - Easy-to-read terminal output

### Client Capabilities
- 🔄 **Auto-Reconnect** - Persistent connection with automatic retry
- 💻 **Cross-Platform** - Works on Windows, Linux, and macOS
- 🕵️ **System Enumeration** - Gather detailed system information
- 🔑 **Privilege Detection** - Check admin/root privileges
- 📂 **File Operations** - Download/upload files
- 🔧 **Command Execution** - Execute system and PowerShell commands

### Advanced Features (Client)
*These are for advanced testing scenarios only:*
- 🗝️ **Persistence Mechanisms** - Registry, cron jobs (optional, disabled by default)
- 🔍 **Sandbox Detection** - Detect VM/sandbox environments (optional)
- 🌐 **Network Scanning** - Enumerate network hosts
- 🔓 **Credential Extraction** - Browser password extraction (Windows)
- 📋 **Clipboard Capture** - Monitor clipboard content

---

## 🚀 Installation

### Prerequisites
```bash
# Python 3.8 or higher
python3 --version

# Git
git --version
```

### Clone Repository
```bash
git clone https://github.com/Sergios9494/advanced-reverse-shell-c2.git
cd advanced-reverse-shell-c2
```

### Install Dependencies
```bash
pip3 install -r requirements.txt
```

---

## 📖 Usage

### 1. Server Setup (Attacker Machine)

```bash
# Start the C2 server
python3 server.py
```

**You will be prompted to confirm authorization before starting.**

### 2. Client Deployment (Target Machine - WITH PERMISSION!)

```bash
# Edit client.py and update the C2_HOST IP address
nano client.py

# Run the client
python3 client.py
```

### 3. Server Commands

Once a client connects, use these commands:

#### Center Commands (Main Menu)
```bash
targets           # List all connected targets
session <id>      # Connect to specific target (e.g., session 0)
sendall <cmd>     # Send command to all connected targets
clear             # Clear screen
quit              # Shutdown server
help              # Display help menu
```

#### Shell Commands (Active Session)
```bash
exit                      # Return to center
check_priv                # Check privilege level
download <filepath>       # Download file from target
upload <filepath>         # Upload file to target
steal_info                # Get system information
<any system command>      # Execute system command
```

---

## 🔧 Configuration

### Server Configuration
Edit `server.py`:
```python
class Config:
    HOST = '0.0.0.0'        # Listen on all interfaces
    PORT = 4444             # C2 listening port
    AES_KEY = b'...'        # Change this in production!
    AES_IV = b'...'         # Change this in production!
```

### Client Configuration
Edit `client.py`:
```python
class Config:
    C2_HOST = '192.168.1.102'  # Your C2 server IP
    C2_PORT = 4444             # Must match server port
    AES_KEY = b'...'           # Must match server key!
    AES_IV = b'...'            # Must match server IV!
```

**⚠️ IMPORTANT:** Change the default AES_KEY and AES_IV in production environments!

---

## 🎯 Use Cases

### Authorized Penetration Testing
- Test incident response capabilities
- Evaluate endpoint detection and response (EDR)
- Assess network segmentation
- Practice threat hunting

### Security Research
- Study C2 communication patterns
- Develop detection signatures
- Test security monitoring tools
- Red team exercises

### Education
- Learn about post-exploitation techniques
- Understand C2 frameworks
- Practice secure coding
- Cybersecurity training labs

---

## 🛡️ Defense & Detection

### Network Indicators
- Persistent outbound connections to single IP/port
- Encrypted traffic without TLS certificates
- Unusual data transfer volumes
- Connections from unexpected processes

### Host Indicators
- Unexpected network connections
- New persistence mechanisms (Registry, cron)
- Unusual process trees
- File system modifications

### Detection Tools
- **Network:** Wireshark, Zeek, Suricata
- **Host:** Sysmon, auditd, osquery
- **EDR:** CrowdStrike, SentinelOne, Microsoft Defender

---

## 📚 Technical Details

### Architecture
```
┌─────────────┐         Encrypted         ┌─────────────┐
│   Client    │◄─────── (AES-256) ────────►│ C2 Server   │
│  (Target)   │         TCP Socket         │ (Attacker)  │
└─────────────┘                            └─────────────┘
      │                                           │
      │                                           │
  Commands                                  Multi-Session
  Execution                                  Management
```

### Encryption
- **Algorithm:** AES-256-CBC
- **Key Exchange:** Pre-shared key (default - should be improved for production)
- **Data Format:** Base64-encoded encrypted JSON

### Communication Protocol
1. Client connects to server
2. All data JSON-serialized
3. JSON encrypted with AES-256
4. Base64-encoded for transport
5. Server decrypts and processes

---

## 🔐 Security Considerations

### ⚠️ Default Configuration Weaknesses
- Hardcoded AES keys (should use key exchange)
- No certificate validation
- No authentication mechanism
- Clear-text config in source

### 🛠️ Recommended Improvements for Production
1. Implement proper key exchange (Diffie-Hellman)
2. Add client authentication
3. Use certificate pinning
4. Obfuscate source code
5. Implement jitter and sleep timers
6. Add C2 domain fronting
7. Use HTTPS instead of raw TCP

---

## 🤝 Contributing

Contributions are welcome for:
- Bug fixes
- Security improvements
- Detection evasion research (ethical only)
- Documentation enhancements

**Please ensure all contributions maintain the educational purpose and legal disclaimer.**

---

## 📄 License

**Educational Use Only**

This software is provided for educational and authorized security testing purposes only. The author assumes no liability and is not responsible for any misuse or damage caused by this program.

---

## 👤 Author

**Sergios9494**
- GitHub: [@Sergios9494](https://github.com/Sergios9494)
- Purpose: Making the internet a safer place through ethical security research

---

## 🙏 Acknowledgments

- MITRE ATT&CK Framework for post-exploitation techniques
- The ethical hacking community
- Security researchers and penetration testers worldwide

---

## 📞 Support

For questions, issues, or security concerns:
- Open an issue on GitHub
- Use this tool responsibly and legally
- Always get written authorization before testing

---

## 🔗 Related Projects

Check out my other security tools:
- [Network Scanner Tool](https://github.com/Sergios9494/network-scanner-tool)
- [Port Scanner Tool](https://github.com/Sergios9494/port-scanner-tool)
- [Subdomain Enum Tool](https://github.com/Sergios9494/subdomain-enum-tool)
- [SSH Brute Tool](https://github.com/Sergios9494/ssh-brute-tool)

---

<div align="center">

**Remember: With great power comes great responsibility. Always hack ethically! 🛡️**

![Security](https://img.shields.io/badge/Security-Ethical%20Hacking-green.svg)
![Education](https://img.shields.io/badge/Purpose-Education-blue.svg)
![Authorization](https://img.shields.io/badge/Requirement-Authorization-red.svg)

</div>
