
1. I did some further investigation on how it would be possible to revoke the Outlook access for a user with expired password. Although this could be achieved with modifying the global Token Lifetime Policies, I wanted to check if there is a per-user approach.
2. I managed to find the PowerShell command - Revoke-AzureADUserAllRefreshToken. Ref. https://docs.microsoft.com/en-us/powershell/module/azuread/revoke-azureaduserallrefreshtoken?view=azureadps-2.0, which could assist in your scenario: The Revoke-AzureADUserAllRefreshToken cmdlet invalidates the refresh tokens issued to applications for a user. The cmdlet also invalidates tokens issued to session cookies in a browser for the user. The cmdlet operates by resetting the refreshTokensValidFromDateTime user property to the current date and time.
Note: Once the refresh token is revoked, the user will not immediately see a prompt to re-authenticate since the access token can remain valid for up to the next 1 hour. Once the access token has expired, the user will be prompted to re-authenticate. This has been later confirmed in my reproduction steps.
1. I have set a reproduction environment with the following specifics:
	1. Authentication Type – Pass-Through Authentication
	2. Password Writeback enabled.
	3. Windows 10 Azure AD joined with Office365 applications installed.
	4. One AD user synchronized to Azure AD.
2. I have changed the user password on-premises and was able to login to Windows 10 device with the cached credentials and open Outlook – successfully send and receive emails.
3. I have connected to Azure AD and have executed the Revoke-AzureADUserAllRefreshToken -ObjectId “User ObjectID”
4. After around 1 hour I was prompted in Outlook to input my password, Outlook became in Disconnected state – unable to send / receive emails.
5. I then set the correct password in Outlook and used another approach, to force the on-prem password to expire - pwdLastSet = 0.
6. Then again I have executed the Revoke-AzureADUserAllRefreshToken -ObjectId “User ObjectID” for the user configured in the Outlook client.
7. After around 1 hour I was prompted for credentials in Outlook, upon input of my password I was requested to change it. This has been successfully done using the Password Writeback. After that Outlook did connect to Exchange and I was able to successfully send and receive emails.
8. During my investigation I was able to compose few PowerShell commands that can help in finding a way to automate it. The main command to this approach is the AzureAD module and Revoke-AzureADUserAllRefreshToken cmdlet.
	 
	#Check local Active Directory password expiry for all users.
	 
	Get-ADUser -filter {Enabled -eq $True -and PasswordNeverExpires -eq $False} –Properties "DisplayName", "msDS-UserPasswordExpiryTimeComputed" |
	Select-Object -Property "Displayname",@{Name="ExpiryDate";Expression={[datetime]::FromFileTime($_."msDS-UserPasswordExpiryTimeComputed")}}
	 
	Ref. https://blogs.technet.microsoft.com/poshchap/2014/02/21/one-liner-get-a-list-of-ad-users-password-expiry-dates/
	 
	#Check local Active Directory password expiry for a single user.
	 
	Get-ADUser -Identity "SAMAccountName" -Properties "DisplayName", "msDS-UserPasswordExpiryTimeComputed" |
	Select-Object -Property "Displayname",@{Name="ExpiryDate";Expression={[datetime]::FromFileTime($_."msDS-UserPasswordExpiryTimeComputed")}} 
	 
	#Connect to Azure AD
	 
	Connect-AzureAD
	 
	#Get Single Azure AD User ObjectID
	 
	Get-AzureADUser -Filter "userPrincipalName eq 'UPN'"
	 
	#Revoke Single User Refresh Token
		 
	Revoke-AzureADUserAllRefreshToken -ObjectId “ObjectID” 
	 
	Note: Please be advised above commands are examples and are provided for testing and development purposes only.
