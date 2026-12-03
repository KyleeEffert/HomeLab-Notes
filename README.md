# HomeLab-Notes

## JellyFin Media Server
Summary: Setup/Created a secure private media server which turns your libray into free, self-hosted, ad-free streaming service under your control by running your own server hardware.

Link to the project: https://budgethomelab.com/guides/jellyfin-setup-guide/

<p align="center">
<img width="50%" height="639" alt="Screenshot 2026-12-01 at 4 33 50 PM" src="https://github.com/user-attachments/assets/0f8b85e4-3d22-49da-9314-d9a5e5f988b8" />
</p>
<p align="center">
Image: Jellyfin streaming via a connected device using the hosted server.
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


-Software
'sudo'
