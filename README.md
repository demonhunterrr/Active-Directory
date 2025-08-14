**Prerequisites**
**Permissions**: You must have explicit written permission to test credentials against the domain

**Environment**: Windows machine with:

PowerShell 5.1 or later

RSAT (Remote Server Administration Tools) installed

Active Directory module available

**Input Files**: Prepare two text files:

**users.txt** - list of usernames (one per line)

**passwords.txt** - list of passwords to test (one per line)

**Running the Script**
.\bruteforcedemonhunter.ps1 -Domain yourdomain.com

.\bruteforcedemonhunter.ps1 -Domain yourdomain.com -UserList .\custom_users.txt -PasswordList .\common_passwords.txt -Delay 2000 -OutputFile .\test_results.txt -MaxAttemptsPerUser 3 -StopOnSuccess

**Execution Policy Note**
If you get a security error, you may need to adjust PowerShell's execution policy:

Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

Don't use this script without written permission from client. **Demonhunter** is not responsible for any legal issue.
