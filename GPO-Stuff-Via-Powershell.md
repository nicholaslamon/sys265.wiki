This week we worked on GPO and honestly, a lot of the PowerShell cmdlets required for the lab were easy to find/understand/use. I can understand the importance of using PS in this lab, however it felt a bit like a waste of time because I had the GUI available. BUT I can see why knowing the cmdlets can be helpful when a GUI is not available.

Anyways here are some of the commands I used this week:

Creating a new OU:
`New-ADOrganizationalUnit -Name "[Name]"`

Deleting an OU with or without Protection:
`Get-ADorganizationalUnit -Identity 'OU=[Name],DC=[Name],DC=[Name]' | Remove-ADOrganizationalUnit -Confirm:$false`
If the protection is present, slap `Set-ADObject -ProtectionFromAccidentalDeletion:$false -PassThru` in between those two.

Moving items to the a different OU:
`Get-AD[Type] [Name of Object] | Move-ADObject -Targetpath 'OU=[Name],DC=[Name],DC=[Name]'`

And lastly searching the Event Log:
I just run `Get-EventLog` and enter the type of logs I'm looking for (So this week I was parsing the System log for a confirmation that PuTTY had installed).

**And yes, the " and ' are specific and are not interchangeable.**