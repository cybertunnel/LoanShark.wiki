# Options

## Expired Screen
These settings will help customize the screen presented to the user when the loaning period expires.
- `logoffTimer`: The time in seconds until the user is logged off after screen is presented.
  - Default of 60 seconds
- `logoutMessage`: The message given to the user when window is presented

## Authentication
These settings will enable you to use Jamf Pro to authenticate users and allow access if they belong in specific group IDs.
- `jamfURL`: The URL of your jamf pro server, example: `mdm.acme.com`
- `authorizedGroupIDs`: The group IDs associated with your admin groups.
  - Method of obtaining this coming soon

```xml
<key>jamfURL</key>
<string>mdm.acme.com</string>
<key>authorizedGroupIDs</key>
<array>
<number>1</number>,
<number>2</number>
</array>
```


## Extension Selections
These settings will help empower your end users in selecting the right extension option.
- `extensionOptions`: The options you want to provide to end users for extending loaners.
```xml
<key>extensionOptions</key>
<array>
  <string>1 Day</string>,
  <string>2 Days</string>
<array>
```