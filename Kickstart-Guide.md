Please be patient as we update our Wiki. 😄 

# Getting LoanShark Assets

1. Go to https://github.com/cybertunnel/LoanShark/releases
2. Downlaod the latest LoanShark-Installer.zip and the LoanShark.app
Unzip it
[ Screenshot ]

# Determine Authentication Method
## Jamf Pro or Shared Secret/Passphrase

Authentication is used to ensure only authorized folks are able to manage the loaner period and configuration. If you have a Jamf Pro instance, it is recommended to use Jamf Pro’s authentication to ensure fill integration.

## Jamf Pro Based Authentication

LoanShark uses the Jamf’s UAPI endpoints to perform the authentication and obtains the authenticated user’s group memberships too perform a check if they are authorized to administer the loaner.

1. Navigate to your Jamf Pro instance, and select the gear in the top right corner to open Jamf Pro’s settings.

[ Screenshot ]

2. Click the `Jamf Pro User Accounts & Groups` under System Settings

[ Screenshot ]

3. Select the group which you want to allow the ability to manage LoanShark under `Jamf Pro User Groups`.

[ Screenshot ]

4. In your navigation bar, copy the URL.
   - Should look like: `https://mdm.acme.com:8443/groups.html?id=1&o=r`
5. Take note of the ID of the group you wish to grant access. In the example the group ID was `1`.
   - You will need this for the [Configuring LoanShark Preferences](#configuring-loanshark-preferences) section of this guide.

*Note: LoanShark supports multiple groups being able to administer the loaning period, perform step 3 and 4 again until all the group IDs you need are recorded.*

## Shared Secret/Passphrase Based Authentication
**Available in: Version 0.3+**

This method is MDM agnostic and might be more ideal in specific situations than the Jamf Pro integration.

*Note: If using the command line interface and/or automation, you need to still generate the SHA256 hash to allow authentication n the command line level in a secure fashion.*

1. Determine the password or passphrase you want to use to authenticate against
   - Example: `SuperMonkey<3Banana2019`
2. Generate a SHA256 hash using your tool of choice
   - You could use an online generator like [this one](https://passwordsgenerator.net/sha256-hash-generator/)
   - You should get a hash like `AA4F41A3CF9478B0C5933B35E847BE4BF5AF13DA002B5AD6C1D67EE6EA88BC56`
     - The above was created using the example passphrase
3. Save the generated hash
   - You will need this in the [Configuring LoanShark Preferences](#configuring-loanshark-preferences) section of this guide.

# Configuring LoanShark Preferences

## Manual Method

## Configuration Profile

## Preference Keys

# Build LoanShark Package

# Deploy
