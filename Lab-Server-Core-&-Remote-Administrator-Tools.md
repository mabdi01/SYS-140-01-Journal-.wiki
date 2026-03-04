A brief (one sentence) summary describing what you did in the lab.

In this lab, I set up a Windows Server Core machine as a file server using only the command
line, joined it to my Active Directory domain, and then used RSAT from AD02 to remotely
install the File Server role, create a Sales share with restricted permissions, and automatically
map the S: drive for Sales-Users members using Group Policy.

• Any commands or instructions that you found useful and will need to use again in the future.
sconfig,whoami,netsh advfirewall firewall set rule group="Remote File Server Resource Manager
Management" new enable=yes ,gpupdate /force,gpresult /r 

• Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.****
Ran ping 10.0.5.6 from FS01 — got 'Destination host unreachable', so the issue was
network-level.
• Checked the Proxmox Hardware settings for FS01 — it was on bridge SYS01000.
• Checked AD02's bridge — it was on SYS01002 (my personal LAN). They were on
completely different networks.
• Changed FS01's bridge to SYS01002 in Proxmox. Ping worked immediately after



• Tried multiple formats (ad02.mohamed.local\mohamed-adm, ad02\mohamed-adm) — all
failed.
• Ran whoami on AD02 — the actual username was ad02\mohamed-admin, not
mohamed-adm.
• Used the correct username and the domain join succeeded right away



Realized the File Server Resource Manager role hadn't been installed on FS01 yet —
those firewall rules don't exist until the role is installed.
• Installed the File Server and FSRM roles on FS01 remotely via RSAT from AD02.
• Re-ran the netsh command — it returned 'Updated 8 rule(s). Ok.' this time.




• Individual labs may also contain specific items to include or questions to answer within your tech journal.
Research and Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group, and then document this process in your tech-journal.  

in Creating the Group Policy to Map the S: Drive:
The goal here was to make the Sales share on FS01 automatically appear as the S: drive for
anyone in the Sales-Users group when they log in, so they don't have to manually connect to
it every time.
I opened Group Policy Management on AD02 through Server Manager. I right-clicked the
SYS-255 OU and created a new GPO called 'Map Sales Drive'. Then I edited it and navigated
to User Configuration, then Preferences, then Windows Settings, then Drive Maps. I created a
new mapped drive set to create the S: drive pointing to \\fs01-mohamed\sales with Reconnect
turned on.
The important part was Item-Level Targeting. Without it, the drive would map for every single
user the policy applies to, not just Sales-Users. Under the Common tab I turned on Item-Level
Targeting, clicked Targeting, added a new Security Group condition, and selected
Sales-Users. This means the drive map only applies if the logged-in user is a member of that
group.
To test it I logged into the WKS machine as Alice and ran gpupdate /force to pull the policy
immediately. Then I ran gpresult /r and could see 'Map Sales Drive' listed under Applied
Group Policy Objects. The S: drive showed up in File Explorer. When I logged in as Bob, who
is not in Sales-Users, the S: drive did not appear at all — exactly as intended


