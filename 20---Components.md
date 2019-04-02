# Components

These components are required for LoanShark to run properly
- LoanShark app
- `.plist` file for preferences
- Jamf Pro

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

### Plist Structure

### Jamf Pro
LoanShark will use Jamf Pro to perform an API call to do an authentication check and check the group IDs the authenticated user is a part of.