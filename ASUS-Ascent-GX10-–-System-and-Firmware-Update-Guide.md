This section provides instructions for updating the operating system, software components, and firmware on the ASUS Ascent GX10. The ASUS Ascent GX10 is powered by NVIDIA DGX OS, an Ubuntu-based Linux distribution optimized for AI workloads.

**Note:**
**Founders Edition Only:** The update procedures described in this guide apply exclusively to the ASUS Ascent GX10 Founders Edition. Devices manufactured by other vendors may follow different update processes.

# Update Methods
For the best performance and compatibility, ASUS strongly recommends using the DGX Dashboard to perform all system updates on your ASUS Ascent GX10.
While standard Ubuntu package management tools are supported, the DGX Dashboard provides the most reliable and validated update workflow for DGX systems.

# Using DGX Dashboard for Updates
The DGX Dashboard serves as the primary interface for managing system updates on the ASUS Ascent GX10. Through the dashboard, users can:

* View available system updates

* Install security patches and OS updates

* Manage NVIDIA driver updates

* Manage firmware updates

* Monitor update status and progress

For detailed steps on accessing and using the DGX Dashboard, refer to the DGX Dashboard User Guide.

**Important Update Precautions:**

Before performing any system or firmware updates:

* Ensure your system is connected to a stable power source

* Save all work and close running applications

* Prepare a recovery or backup plan

* Schedule updates during maintenance windows when possible

# Manual System Updates
**Note:** Manual updates are supported but not recommended. For optimal stability and compatibility, always use the DGX Dashboard when available.

If the DGX Dashboard is unavailable, advanced users may perform updates manually by following these steps:

1. Open a remote or local terminal on the ASUS Ascent GX10 device.

2. Run the following commands:


--------------------------------------------------------------------------
sudo apt update

sudo apt dist-upgrade

sudo fwupdmgr refresh

sudo fwupdmgr upgrade

sudo reboot

--------------------------------------------------------------------------
These commands will:

* Update the package lists and upgrade all installed packages (including OS components and drivers)

* Refresh the firmware metadata and upgrade all firmware components

* Reboot the system to apply updates

# Update Best Practices

**Use the DGX Dashboard:** Always prefer the DGX Dashboard for system updates to ensure compatibility and optimal performance

**Regular updates:** Check for updates regularly, especially security patches

**Backup before major updates:** Always backup critical data before major system changes

**Stable power:** Ensure your system has a stable power supply during updates

**Maintenance windows:** Schedule updates during planned maintenance windows when possible