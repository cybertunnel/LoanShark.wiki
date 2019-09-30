Please be patient as we update our Wiki. 😄 

These components are required for LoanShark to run properly:
- `LoanShark.app`
- A `com.github.cybertunnel.LoanShark.plist` file either in `/Library/Preferences` or in the `~/Library/Preferences` folder(s)
  - If using a Configuration Profile, ensure it is applying preferences for `com.github.cybertunnel.LoanShark`
- Jamf Pro (optional)
  - Although optional, for best experience and integration it is suggested to use Jamf Pro

# LoanShark

## LoanShark Application

LoanShark is a sand-boxed application that runs in user-mode. In other words, LoanShark doesn't have administrative rights, and it's capabilities are tightly controlled by Apple.

## LoanShark Structure

| Folder | Use |
|:--- | :--- |
| /Library/Application Support/LoanShark/LoanShark.app | The Application |
| /Library/Application Support/LoanShark/com.github.cybertunnel.LoanShark.launch.sh | script which the LaunchAgent calls on |
| /Library/Preferences/com.github.cybertunnel.LoanShark.plist | `.plist` with the preference settings |
| /Library/LaunchAgents/com.github.cybertunnel.LoanShark.plist | LoanShark LaunchAgent |
| postinstall | `postinstall` script that runs when package gets installed that loads the LaunchAgent |

