Before patching, send a message in the SPICE Discord $`\textcolor{green}{\text{@CONTRIBUTOR}} `$ with a time that maintenance will be happening to ensure nobody is using a host that will be going down. **Try to send a message at least a couple of hours in advance.**

All credentials for SPICE hosts can be found in LastPass and BitWarden.

[Wireguard setup can be found here]() TO BE LINKED

----

1. Start your patching journey by opening up... 
   1. the [SPICE Bi-Weekly Patching Form](https://forms.gle/rcJVsGJc2MdASRvC8) 
   2. the [SPICE Main Inventory Airtable](https://airtable.com/appOyKJqmJ537385C/tbl9fvRLAEuFpOqRy/viwdGFbvveXH2OHZg?blocks=hide) 
   3. the [SPICE-autopatching](https://github.com/UMCST/SPICE-autopatching) GitHub repo web page


2. Make sure you are connected through a jumpbox external connection while patching **DO NOT patch via the WireGuard VPN** 
   
   Connection example: `ssh spiceadmin@<garlic/juniper>.e<dcp/mapa>.spicelab.org -p <2222>` 

   Connections to emapa and edcp addresses are only allowed on campus, or off campus via the UMS Remote Access VPN(Viscosity client on macOS/Windows)

3. ssh into tarragon from the jumpbox 
4. Prepare to patch! 
   - All patching should be done through a tmux session on the jumpbox Locate the autopatching playbook(in the home directory of spiceadmin) 
   - Verify that all hosts in the inventory.ini file are available to be patched at this time 
   - Run the autopatching playbook 
   - If a host did not reboot, check to see if it has been rebooted in the last 30 days. If not, reboot the host. 
5. Record the output in the patching form 
6. Manually patch the remaining hosts 
   - Patch the jumpbox last 
   - Patch PCP hosts via terraform2 host
   - Manually patch any hosts that failed autopatching 
7. Record the output in the patching form 
8. Before sending off the form, update the airtable records for each host 
   - Under “TASK: linux reboot if needed” , if any have not “skipped” , then they were rebooted, and need the airtable record updated for that 
9. Make sure any essential services, Wireguard, Kibana, etc. are working properly by actually using them, not just running systemctl status