# Components

These components are required for LoanShark to run properly
- LoanShark app
- `.plist` file for preferences
- Jamf Pro (_optional_)

## LoanShark

### LoanShark Application
LoanShark is a sand-boxed application,running in user-mode. In other words, LoanShark doesn't have admin rights, and its capabilities are tightly controlled by Apple.

### LoanShark Structure
| Folder | Use |
|:--- | :--- |
| /Library/Application Support/LoanShark/LoanShark.app | The Application |
| /Library/Application Support/LoanShark/com.github.cybertunnel.LoanShark.launch.sh | script which the LaunchAgent calls on |
| /Library/Preferences/com.github.cybertunnel.LoanShark.plist | `.plist` with the preference settings |
| /Library/LaunchAgents/com.github.cybertunnel.LoanShark.plist | LoanShark LaunchAgent |
| postinstall | `postinstall` script that runs when package gets installed that loads the LaunchAgent |

### Plist Structure
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>KeyName</key>
        <string>String Value</string>

        <key>ArrayName</key>
        <array>
          <string>String Name</string>
          <string>String Name2</string>
        </array>

        <key>Bool Name</key>
        <true/>

        <key>Number Name</key>
        <number>733</number>
</dict>
</plist>
```

### Jamf Pro
LoanShark will use Jamf Pro to perform an API call to do an authentication check and check the group IDs the authenticated user is a part of.