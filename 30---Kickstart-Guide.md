# Kickstart Guide

![LoanShark Logo](https://user-images.githubusercontent.com/23121750/55338309-71916300-546e-11e9-8517-b3d5cbd4ffbd.png)

## Step 1: Getting LoanShark Assets
1. Go to https://github.com/cybertunnel/LoanShark/releases
2. Download the latest LoanShark-Installer.zip & the LoanShark.app
3. Unzip it

Screenshot Placeholder


## Step 2: Determine Authentication Method (Jamf Pro or Shared Secret)
Authentication is used to ensure only authorized folks are able to management the loaner period and configuration. If you have Jamf Pro, it is recommened to use Jamf Pro's authentication to ensure full integration.

### Jamf Pro Based Authentication
LoanShark uses the Jamf API to perform the authentication and obtains the authenticated user's group membership(s) to perform a check fi they are authorized to administer the loaner.

1. Navigate to your Jamf Pro instance, and select the gear in the top right corner to open Jamf Pro's Settings.

![Jamf Pro Settings](https://user-images.githubusercontent.com/23121750/55482886-6fa4dc80-55f3-11e9-8e1d-e660dcab4a90.png)

2. Click the `Jamf Pro User Accounts & Groups` under *System Settings*

![Users & Groups](https://user-images.githubusercontent.com/23121750/55482979-a4b12f00-55f3-11e9-927f-c4441709c976.png)

3. In this pane, select the group which you want to be able to manage LoanShark under `Jamf Pro User Groups`.

![Jamf Pro Group Membership](https://user-images.githubusercontent.com/23121750/55483280-45075380-55f4-11e9-9b72-0f361aa96192.png)

4. In your navigation bar, copy the URL.

Should look like this: `https://mdm.acme.com:8443/groups.html?id=1&o=r`

In this case, `id=1` is that group's ID.

So in the *Configuring LoanShark Preferences* you would input this ID of `1` into the array.

*Note:* LoanShark supports multiple groups being able to administer the loaning period, perform step 3 and 4 again until all the group IDs you need are recorded.

### Shared Secret Based Authentication (0.3+)
This method is MDM agnostic and might be more ideal in specific situations than the Jamf Pro integration.

*Note:* If using the command line interface and/or automation, you need to still generate the SHA256 hash to allow authentication on the command line level in a secure fasion.

1. Determine the password or passphrase you want to use to authenticate against
2. Generate a SHA256 hash using your tool of choice
    - I used an online generator like [this one](https://passwordsgenerator.net/sha256-hash-generator/)
3. Save the generated hash and place it in the `sharedSecret` preference
4. Set the `sharedSecretAuth` to `True` or `YES` to let LoanShark know to use SharedSecret instead of the Jamf Pro integration.

## Step 3: Configuring LoanShark Preferences

### Manual Method
*Note:* Manually entering the keys via. `payload/Library/Preferences/com.github.cybertunnel.LoanShark.plist` is the default method. However, this enables the user to change these preferences if they have admin(sudo) access.

In `payload/Library/Preferences` you will find `com.github.cybertunnel.LoanShark.plist`

This is a Property List (plist) in XML format which contains settings which LoanShark uses to provide a custom experience.

A good editor is either Xcode (free on the Mac App Store) or PlistEdit Pro, available at https://www.fatcatsoftware.com/plisteditpro/

Screenshots




### Configuration Profile Method
*Note:* If using Jamf Pro, it is best to upload the plist to the Custom Payload section of the Configuration Profile Creation screen. This would automatically create a configuration profile for use inside your environment.

Update the below configuration profile with the correct values for your configuration
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1">
    <dict>
        <key>PayloadUUID</key>
        <string>FF1D8EE8-F7D6-4159-818F-64B694B22FD7</string>
        <key>PayloadType</key>
        <string>Configuration</string>
        <key>PayloadOrganization</key>
        <string>Acme Corporation</string>
        <key>PayloadIdentifier</key>
        <string>FF1D8EE8-F7D6-4159-818F-64B694B22FD7</string>
        <key>PayloadDisplayName</key>
        <string>LoanShark Configuration</string>
        <key>PayloadDescription</key>
        <string/>
        <key>PayloadVersion</key>
        <integer>1</integer>
        <key>PayloadEnabled</key>
        <true/>
        <key>PayloadRemovalDisallowed</key>
        <true/>
        <key>PayloadScope</key>
        <string>System</string>
        <key>PayloadContent</key>
        <array>
            <dict>
                <key>PayloadUUID</key>
                <string>C86CE3CB-68E6-4BFD-B207-94A4A8A1C99E</string>
                <key>PayloadType</key>
                <string>com.apple.ManagedClient.preferences</string>
                <key>PayloadOrganization</key>
                <string>Acme Corporation</string>
                <key>PayloadIdentifier</key>
                <string>C86CE3CB-68E6-4BFD-B207-94A4A8A1C99E</string>
                <key>PayloadDisplayName</key>
                <string>Custom</string>
                <key>PayloadDescription</key>
                <string/>
                <key>PayloadVersion</key>
                <integer>1</integer>
                <key>PayloadEnabled</key>
                <true/>
                <key>PayloadContent</key>
                <dict>
                    <key>com.github.cybertunnel.LoanShark</key>
                    <dict>
                        <key>Forced</key>
                        <array>
                            <dict>
                            <key>mcx_preference_settings</key>
                            <dict>
                                <key>lockoutMessage</key>
                                <string>This loaning period has expired. Please return to the IT member listed below.</string>
                                <key>logoffTimer</key>
                                <integer>60</integer>
                                <key>jamfURL</key>
                                <string>mdm.acme.com</string>
                                <key>authorizedGroupIDs</key>
                                <array>
                                    <integer>1</integer>
                                    <integer>2</integer>
                                </array>
                                <key>extensionOptions</key>
                                <array>
                                    <string>1 Day</string>
                                    <string>3 Days</string>
                                    <string>5 Days</string>
                                    <string>7 Days</string>
                                    <string>1 Week</string>
                                    <string>2 Weeks</string>
                                    <string>3 Weeks</string>
                                    <string>1 Month</string>
                                </array>
                            </dict>
                        </dict>
                    </array>
                </dict>
            </dict>
        </dict>
    </array>
</dict>
</plist>
```

### Preference keys to set

| Key Name | Type | Default | Description | Required | Example |
| :------- | :--: |:-----: | :--------- | :------: | :------ |
| jamfURL | String | `none` | The url to your Jamf Pro instance. If not using Jamf Pro for authentication, checkout the `sharedSecret` key | yes | `mdm.acme.com` |
| authorizedGroupIds | Array of Numbers | `none` | The Jamf Pro user group memberships of users who should be able to access LoanShark's management interfaces | yes | `1` |
| extensionOptions | Array of Strings | `None Set`| The options available for the user to select as extension possibilities | yes | `1 day` |
| logOffTimer | Number | 60 | The amount of time, in seconds, until the user gets logged out after the Expiration screen gets displayed | no | `120` for 2 minutes |
| lockoutMessage | String | `none` | The message displayed to the end user which the loaning period expires | yes | `Please return to your IT folks` |
| enableDebugging | Bool | `false` | The ability to access debugging menus and features, read more [here](https://github.com/cybertunnel/LoanShark/wiki/70---Advanced#enabling-debugging-mode) | no | `YES` |
| sharedSecret | String | `none` | This is a SHA256 hash of a password/secret. This enables authentication via. Command Line Interface, along with use without Jamf Pro | no (yes if using CLI) | `D5F0EEA436EEC8980AAF136DE992A8ACBACEDBEF802390F56433988B28CBF181` |
| sharedSecretAuth | Bool | `false` | Ability to use the shared secret for authentication instead of username and password | `NO` | `YES` |
| jamfCloud | Bool | `false` | Use Jamf Cloud's 443 port instead of the default 8443 | `NO` | `YES` |

## Step 4: Generating LoanShark.pkg
1. Is the `payload/Library/Preferences/com.github.cybertunnel.LoanShark.plist` configured?
2. Have you copied the LoanShark.app into: `payload/Library/Application Support/LoanShark/`?

Please double check all the above, then execute the `build_pkg.sh` located in the Installer folder in the Terminal.

Screenshot

If everything worked you should get the LoanSharkInstaller-xxxxx.pkg under the scripts folder:

Screenshot

## Step 5: Upload into Jamf Pro
You need to upload the LoanSharkInstaller-xxxxx.pkg into Jamf Pro. Depending on your deployment style, you may want this to be one of the first few policies which executes on a loaner machine.

## Grab a 🍺, Have Fun Testing! 🧪