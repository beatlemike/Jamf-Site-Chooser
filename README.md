<img src="Jamf%20Site%20Chooser%20Icon.png" alt="Jamf Site Chooser" width="128">

# Jamf Site Chooser
![platform][platform-Jamf-shield] ![language][language-zshell-shield] ![language][language-bash-shield] ![ui][ui-swiftDialog-shield] ![api][api-Jamf Pro-shield] ![api][api-Jamf Classic-shield]

**macOS** scripts for use in **Jamf** that let a user or tech pick a Jamf Pro Site from a swiftDialog list and move the computer to it.

---

## Overview

| Script | Bearer Token | Basic Auth | Extra swiftDialog Options |
|--------|--------------|------------|---------------------------|
| [Choose Jamf Site](Choose%20Jamf%20Site.zsh) | ✅ | ❌ | ✅ |
| [Choose Jamf Site Mini](Choose%20Jamf%20Site%20Mini.sh) | ❌ | ✅ | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Shows a swiftDialog drop-down of Jamf Pro Sites from a Jamf parameter
- Moves the computer's Jamf Pro record to the Site that was picked

---

## Where It Looks

**swiftDialog:**
```
dialog (from $PATH)
```

**Temp file:**
```
/tmp/Set_Site.xml
```

**Jamf Pro API:**
- `<Jamf URL>/api/v1/auth/token` (Choose Jamf Site only)
- `<Jamf URL>/JSSResource/computers/serialnumber/<serial>/subset/general`

---

## How It Works

**Choose Jamf Site**

1. **Get a token**
   - Gets a Jamf Pro API bearer token with the account in Parameters 5 and 6

2. **Pick a Site**
   - Shows a swiftDialog drop-down of the Sites in Parameter 7
   - Adds any extra swiftDialog options from Parameters 8 and 9 (e.g. `--blurscreen`, `--quitkey x`)

3. **Move the computer**
   - Writes the Site to `/tmp/Set_Site.xml`
   - Updates the computer's record by serial number through the Classic API

**Choose Jamf Site Mini**

1. **Pick a Site**
   - Same drop-down as above
2. **Move the computer**
   - Updates the computer's record with basic auth instead of a bearer token

---

## Usage

Intended to be deployed as a Jamf policy:

- Must be run as root (Jamf handles this)
- Needs a logged-in user and swiftDialog installed
- Needs a Jamf Pro API account that can update computer records

**Parameters:**

| Parameter | Variable | Description | Default |
|-----------|----------|-------------|---------|
| Parameter 4 | `JSS_URL` | Jamf URL (eg: https://ORG.jamfcloud.com) | None |
| Parameter 5 | `apiUsername` | Jamf API username | None |
| Parameter 6 | `apiPassword` | Jamf API password | None |
| Parameter 7 | `sites` | Comma-separated list of Site names | None |
| Parameter 8 | | Extra swiftDialog option (e.g. `--blurscreen`) | None |
| Parameter 9 | | Extra swiftDialog option (e.g. `--quitkey x`) | None |

---

## Notes for Developers

- Choose Jamf Site Mini uses basic auth on the Classic API, which current Jamf Pro versions turn off by default, so use Choose Jamf Site unless basic auth is enabled
- Site names in Parameter 7 have to match the Sites in Jamf Pro exactly
- Neither script invalidates its token or deletes `/tmp/Set_Site.xml` when it's done

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green
[language-bash-shield]: https://img.shields.io/badge/language-bash-green
[ui-swiftDialog-shield]: https://img.shields.io/badge/ui-swiftDialog-yellow
[api-Jamf Pro-shield]: https://img.shields.io/badge/api-Jamf_Pro-purple
[api-Jamf Classic-shield]: https://img.shields.io/badge/api-Jamf_Classic-purple
