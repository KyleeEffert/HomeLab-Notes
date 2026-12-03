# HomeLab-Notes

## JellyFin Media Server
Summary: Setup/Created a secure private media server which turns your libray into free, self-hosted, ad-free streaming service under your control by running your own server hardware.

Link to the project: https://budgethomelab.com/guides/jellyfin-setup-guide/

<p align="center">
<img width="50%" height="606" alt="Screenshot 2026-12-03 at 3 05 18 PM" src="https://github.com/user-attachments/assets/7007201f-b8ac-4e37-8ade-171873382a62" />
</p>
<p align="center">
Image: Error: Could not create docker. Resolved: Required file change in ownership.
</p>

### (10/27/2026)-(11/29/2026):**
I started this project, collaborating with others, to learn more about the basics of Linux, Virtual Machines (VM), and know more about foundational smaller cybersecurity processes such as private servers.

**Key Takeaways**
- Jellyfin transcodes the file so instead of overloading the CPU it offloads the work to the GPU so it can play high resolution streams.
- Research/get a deeper understanding of docker and nano.
- 

**Overcomming Challenges**
- Struggled with inputting docker (not knowing what the docker's purpose was), but ultimately figured out that it contained the instructions to launch the Jellyfin server.
- Logs: Got an Unhandled exception error. Fix: required a file change in ownership (chown) 

Notes: 
-Software
'sudo'
Setting up VM was easy and the intial directeions were as well. However, when the steps were not specificn to Mac or skipped intermediate steps. 
