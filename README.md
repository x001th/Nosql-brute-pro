# NoSQL Injection Bruteforce Tool 
## 📸 Demo

![NoSQL Brute Force Tool Screenshot](Screenshot%20From%202026-12-28%2006-35-08.png)

An advanced Bash-based tool designed to exploit NoSQL injection vulnerabilities, specifically targeting MongoDB `$regex` operators. It performs character-by-character extraction of passwords or flags with high reliability and customizable options.

**Disclaimer:** This tool is intended for educational purposes and authorized penetration testing (CTFs, Bug Bounties) only. Do not use this against any system without explicit permission. The author is not responsible for any misuse.

## Key Features

- **Robust and Stable**: Built-in retry logic, timeouts, and error handling to prevent false negatives.
- **Smart Character Sets**: Choose from `alnum`, `ascii`, `hex`, or define a `custom` charset to speed up attacks.
- **Flexible Detection**: Customizable success patterns (e.g., `"logged":1`, `"success":true`) to match any target application.
- **Stealth Mode**: Configurable delay between requests to bypass rate-limiting and WAFs.
- **Professional Reporting**: Auto-generates logs (`nosql_brute.log`) and result files (`results.txt`) with statistics.
- **HTTP Flexibility**: Supports both `GET` and `POST` methods, custom headers (Auth tokens), and dynamic parameters.

## Installation

No complex dependencies required. Just clone the repository and make the script executable.

```bash
git clone https://github.com/YOUR_USERNAME/nosql-brute-pro.git
cd nosql-brute-pro
chmod +x nosql_brutforce.bash
