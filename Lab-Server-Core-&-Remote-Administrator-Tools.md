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


The end goal 



