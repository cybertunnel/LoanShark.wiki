# Advanced

## Enabling Debugging Mode
LoanShark has a built in debugging mode which will have access to the debugging menu. The debugging menu will enable you to access every component of LoanShark regardless of access.

### To enable debugging
Create a Configuration Profile or write the key `enableDebugging` to `true` in `/Library/Preferences/com.github.cybertunnel.LoanShark.plist`
Example:
```xml
<dict>
  <key>enableDebugging</key>
  <true/>
</dict>
```