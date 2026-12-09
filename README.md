# PowerShell SysAdmin Scripts

Collection of **PowerShell 7+** automation scripts for **Active Directory**, **DNS**, **Windows File Servers**, and **Action1** RMM management.

If you find these scripts useful, feel free to support my work:

[![Buy Me A Coffee](https://buymeacoffee.com)](https://buymeacoffee.com)

---

## 📂 Repository Contents

### Active Directory & Windows Server (Root)
* **`pws7_AD_dns_check.ps1`**  
  Retrieves all computer accounts from Active Directory, verifies their DNS records (`A` and `PTR`), identifies missing or mismatched entries, and sends an HTML/email summary report.
* **`pws7_FS_server_free_space.ps1`**  
  Queries Windows servers from Active Directory to check available disk space and sends an email alert whenever any volume drops below **20% free space**.

### `Action1/`
* Custom scripts and automation tasks designed for deployment via **Action1 RMM** *(add a brief note here on what is inside the folder)*.

---

## 🛠️ Prerequisites
* **PowerShell 7.0+** (`pwsh`)
* **RSAT: Active Directory Domain Services** (`ActiveDirectory` PowerShell module)
* Network access to an internal **SMTP relay/server** for email notifications

## 🚀 Usage
1. Clone the repository:
   ```powershell
   git clone https://github.com
   cd Powershell
   ```
2. Open the desired `.ps1` script and configure the **SMTP**, **Sender/Recipient email**, and **SearchBase (OU)** variables at the top of the file.
3. Run using PowerShell 7:
   ```powershell
   pwsh -File .\pws7_AD_dns_check.ps1
   ```

## 📄 License
Distributed under the **MIT License**. See `LICENSE` for more information.
