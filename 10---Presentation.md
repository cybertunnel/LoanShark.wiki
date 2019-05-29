# Presentation

## Why LoanShark?
Having a loaner pool is nice, but managing a loaner pool not so much. The person who loaned out the device has to constantly check up on the user and sometimes manually reach out to the end user to have them returned. In some cases, people never will return that loaned laptop. LoanShark provides a pleasant experience to both the user loaning out the device, and the user receiving the loaning device.

## From an End-User Perspective
For the end-user, the process is fairly simple:
1. LoanShark gets installed on the system
2. User who manages loaners will configure LoanShark
3. End user will receive the loaner with LoanShark enabled.
4. User will get a notification every day of the time remaining on the loaning period.
5. When loan period is under 15 days remaining, the notification will include a option to request an extension.
6. When the loan period expires, the user will be greeted with a Lock Window with an auto-log off of 1 minute and contact information of the period who issued the loaner.

## From an Administrator Perspective
For an administrator, it is easy to know what the user needs/wants.
1. Administrator recieves request for loaner.
2. LoanShark is configured after authenticating to LoanShark using the Jamf Pro API or Shared Secret (0.3+)
3. Hand off loaner to end user.
4. Wait for extension request via. email or loaner to be returned.
5. Perform extension request if desired.
6. Remove LoanShark Preferences, and restart the process again.