 
Renewing my ADFS SSL Certificate
Wednesday, January 10, 2018
5:10 PM
	SSL certificate about to expire:
	 
	 
	
	 
	 
	Already renewed it from Digicert, and exported the private key
	 
	1. Install de SSL certificate on each ADFS server and WAP server:
		a. Open MMC and import the private key or double click on the .pfx file (In this case I will do it by importing it from MMC)
		 
	 
	
	 
	 
	Open MMC from start menu type MMC:
	 
	 
	
	 
	 
	Once opened click on File > Add or remove Snap-ins:
	 
	 
	
	 
	 
	Select Certificate and click Add or double click on it:
	 
	 
	
	 
	 
	Select Computer Account:
	 
	 
	
	 
	 
	In the following screen select Local computer: (the computer this console is running on) then Finish and Ok:
	 
	
	 
	 
	Then expand Certificates (Local Computer) > Personal > Right click on Certificates > All tasks > Import and locate the new certificate:
	 
	 
	
	 
	 
	Follow the Certificate import wizard:
	 
	 
	
	 
	 
	Click Browse and locate the certificate:
	 
	 
	
	 
	 
	Choose Personal Information Exchange (*.pfx,*.p12) and open the pfx of the new certificate: 
	 
	
	 
	 
	Click Next: 
	 
	
	 
	 
	If the key has a password type it and click Next:
	 
	
	 
	 
	In the following screen make sure the certificate is placed in the Personal store and click Next:
	 
	
	 
	 
	Then Finish:
	 
	 
	
	 
	 
	OK:
	 
	
	 
	 
	The Certificate will be exported:
	 
	
	 
	 
	Open Windows PowerShell with Admin privileges to set the new certificate as the ADFS service communication certificate:
	 
	You can find the certificate thumbprint by running: dir Cert:\LocalMachine\My\ it will show you all certificates installed, in my case I have both the one that will expire and the new one, so if you are not sure which thumbprint to choose then compare the result from the cmdlet with the certificate thumbprint from the certificate properties in MMC, or delete the old one:
	 
	 
	
	 
	 
	
	 
	 
	As per the capture above the new certificate thumbprint is not the selected one from the list of certificates given in PowerShell, instead it is the last one:
	 
	 
	
	 
	 
	Then set the new certificate as the SSL certificate for ADFS services:
	 
	 
	
	 
	 
	Additional Notes:
	· The Set-AdfsSslCertificate cmdlet is a multi-node cmdlet; this means it only has to run from the primary and all nodes in the farm will be updated. This is new in Server 2016. On Server 2012 R2 you had to run Set-AdfsSslCertificate on each server.
	 
	Set Service Communication certificate:
	 
	In the previous section we ran the Set-AdfsSslCertificate cmdlet.  Now we must also run the Set-ADFSCertificate to complete the process.  Execute the Set-ADFSCertificate command only on the Primary ADFS node.  If you are not sure which is primary, run  Get-AdfsSyncProperties.  Note this command is not to be executed on every AD FS server.  It is to be executed once.  We have to instruct AD FS to use the new certificate for the service communications cert. This is done using PowerShell:
	 
	 
	
	 
	 
	Re-start the ADFS services as the warning says:
	 
	 
	
	 
	 
	Verify the certificate binding by running netsh http show sslcert:
	 
	 
	
	 
	 
	As you can see on port 443 and 49449 the new certificate is already added, if they are missing then you can add it:
	 
	 
	PS C:\Users\administrador.HGHTRAINDC1> netsh
	netsh>http
	netsh http>
	 
	Then add the services:
	 
	add sslcert hostnameport="adfs.hghassist.com:443" certhash=00b6d09db5c5728d9d24064c1e407158d40c9588 appid={5d89a20c-beab-4389-9447-324788eb944a} certstorename=MY sslctlstorename=AdfsTrustedDevices clientcertnegotiation=disable
	 
	add sslcert hostnameport="adfs.hghassist.com:49443" certhash=00b6d09db5c5728d9d24064c1e407158d40c9588 appid={5d89a20c-beab-4389-9447-324788eb944a} certstorename=MY sslctlstorename=AdfsTrustedDevices clientcertnegotiation=disable
	 
	add sslcert ipport="localhost:443" certhash=00b6d09db5c5728d9d24064c1e407158d40c9588 appid={5d89a20c-beab-4389-9447-324788eb944a} certstorename=MY sslctlstorename=AdfsTrustedDevices clientcertnegotiation=disable
	 
	 
	Set SSL certificate on all WAP servers:
	 
	 
	
	 
	 
	Re-start the ADFS service:
	 
	 
	
	 
	 
	The test that everything is working properly:
	 
	By either navigating to: https://adfs.hghassist.com/adfs/ls/idpinitiatedsignon.htm 
	 
	
	 
	Sign In
	https://adfs.hghassist.com/adfs/ls/idpinitiatedsignon.htm
	 
	 
	Or Portal.office.com 
	 
	 
	
	 
	 
	 
	
	 
	 
	 
	
	 
	Now you can proceed to delete the old certificate and you are good to go…!!!
	 
	You can verify the new certificate is installed in the ADFS Manager:
	 
	 
	

