
---

# ✅ Improved `ipinfo.sh` (Colored + Error Handling)

```bash
#!/bin/bash

# ==============================
# IPINFO Lookup Script
# Author: Rana Sen
# ==============================

# Colors
RED="\e[31m"
GREEN="\e[32m"
YELLOW="\e[33m"
BLUE="\e[34m"
RESET="\e[0m"

TOKEN="${IPINFO_TOKEN}"

# Check token
if [ -z "$TOKEN" ]; then
    echo -e "${RED}[!] Error: IPINFO_TOKEN not set${RESET}"
    echo -e "${YELLOW}Set it using:${RESET} export IPINFO_TOKEN=your_token"
    exit 1
fi

# Check input file
if [ -z "$1" ]; then
    echo -e "${RED}[!] Usage:${RESET} $0 <ip_list_file>"
    exit 1
fi

if [ ! -f "$1" ]; then
    echo -e "${RED}[!] File not found:${RESET} $1"
    exit 1
fi

echo -e "${BLUE}[*] Starting IP Lookup...${RESET}\n"

while read -r host; do
    if [ -z "$host" ]; then
        continue
    fi

    echo -e "${GREEN}[+] Checking:${RESET} $host"

    RESPONSE=$(curl -sk --max-time 10 "https://ipinfo.io/$host?token=$TOKEN")

    if echo "$RESPONSE" | grep -q "error"; then
        echo -e "${RED}[!] Failed to fetch data for $host${RESET}\n"
    else
        echo "$RESPONSE"
        echo -e "${YELLOW}----------------------------------------${RESET}"
    fi

done < "$1"

echo -e "\n${BLUE}[*] Completed.${RESET}"
```

---

# ✅ Improved `shortasn.sh` (Colored + Error Handling)

```bash
#!/bin/bash

# ==============================
# ASN to IP Extractor
# Author: Rana Sen
# ==============================

RED="\e[31m"
GREEN="\e[32m"
YELLOW="\e[33m"
BLUE="\e[34m"
RESET="\e[0m"

if [ -z "$1" ]; then
    echo -e "${RED}[!] Usage:${RESET} $0 <ASN>"
    exit 1
fi

ASN="$1"

echo -e "${BLUE}[*] Fetching IP ranges for ${ASN}...${RESET}"

DATA=$(curl -sk --max-time 15 "https://api.hackertarget.com/aslookup/?q=$ASN")

if [ -z "$DATA" ]; then
    echo -e "${RED}[!] Failed to fetch ASN data.${RESET}"
    exit 1
fi

echo "$DATA" \
| grep -Eo '([0-9]+\.){3}[0-9]+/[0-9]+' \
| mapcidr > ips.txt

if [ $? -eq 0 ]; then
    echo -e "${GREEN}[+] IP list saved to ips.txt${RESET}"
else
    echo -e "${RED}[!] mapcidr failed. Is it installed?${RESET}"
    exit 1
fi

echo -e "${BLUE}[*] Completed.${RESET}"
```

# 🚀 Usage

```bash
export IPINFO_TOKEN=your_token_here
chmod +x *.sh
./ipinfo.sh ips.txt
./shortasn.sh AS15169
```

---
