Enable  Audit and Debug Logs

viernes, 5 de enero de 2018
13:56

Enable Audit logs on ADFS Servers:
	1. From Admin PowerShell on each ADFS server run: 
	Import-Module ADFS
	Set-ADFSProperties -LogLevel $((Get-ADFSProperties).LogLevel + "SuccessAudits" + "FailureAudits")
	
	2. From Admin Command Prompt run: 
	AUDITPOL /SET /SUBCATEGORY:"Application Generated" /FAILURE:ENABLE /SUCCESS:ENABLE
	net stop adfssrv && net start adfssrv (Note: this will restart the ADFS services)
	
	3. The logs will be shown in "Security" logs on Event Viewer.
	

Enable ADFS Debugging logs:
	
	1. Open an admin command prompt and run the following command: 
	wevtutil sl "AD FS Tracing/Debug" /l:5
	net stop adfssrv && net start adfssrv
	2. Open Event Viewer 
	3. Enable the 'Show Analytic and Debug Logs' option under the View menu 
	4. Expand Application and Services Logs > AD FS Tracing > Debug.
	5. Right-click Debug log and select Enable Log.
	6. Reproduce the issue

To Review the Logs:
	1. Open Event Viewer
	2. Expand Application and Services Logs > AD FS Tracing > Debug.
	3. Right-click Debug and select Disable Log.
	4. Right-click Debug and select Save All Events As… and save the events in a convenient location.
	5. Be sure to save the display information in relevant languages.
	6. On the Event View menu bar select Action > Open Saved Log…
	7. Navigate to the newly opened saved log.
	8. Filter on: 
		Event IDs: 77, 111, 112, 133, 54, 128, 151, 140

	
