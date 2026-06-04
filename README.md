🧠 Advanced SQLMap Toolkit (Wrapper Script)

This project is an automated SQL injection testing and database enumeration toolkit built on top of sqlmap. It streamlines vulnerability scanning, database discovery, and structured data extraction into a single interactive Bash script.

🚀 Features
⚡ Automated SQL injection detection using sqlmap
🗄️ Database enumeration (lists all available DBs)
📊 Table discovery and filtering (focus on user-related tables)
🔐 Column analysis (detects password/hash-related fields)
📥 Automated data dumping for sensitive columns
🧾 Saves extracted results into organized files
🎨 Colored terminal UI for better readability
📂 Auto-creates output directory for scan results
🧪 Uses advanced sqlmap options (tamper, risk, level, retries)
⚙️ Workflow
User inputs target URL via nano
Script checks for SQL injection vulnerability
If vulnerable:
Extracts databases
Lists tables
Identifies user-related tables
Finds username/password columns
Dumps data automatically
Saves results in:
sqlmap_results/
extracted_hashes.txt
📁 Output Structure
sqlmap_results/ → full sqlmap logs and scan data
extracted_hashes.txt → extracted credentials/hashes
🛠️ Requirements
bash
sqlmap
Linux environment (Kali recommended)
⚠️ Disclaimer

This tool is intended only for educational and authorized security testing purposes. Unauthorized use against systems you do not own is illegal.
## Installation

```bash
git clone https://github.com/whoami136/SQLMap-Wrapper.git
cd SQLMap-Wrapper
bash sqlmap.sh
```
## Requirements

- Kali Linux / Linux
- SQLMap

Install:

```bash
sudo apt update
sudo apt install sqlmap -y
```
