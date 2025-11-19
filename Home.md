# Welcome to the **ASUS Ascent GX10** Wiki

## Release Notes
- 7.2.3-3-20251007074705
    - First NVIDIA DGX OS ISO image file release for the ASUS Ascent GX10 based on DGXOS-7.2.3-2025-10-04-06-28-28-arm64.iso.

## Getting Started

### Initial Setup

This guide walks you through setting up your **ASUS Ascent GX10** for the first time — either when you first unbox it or after reinstalling the operating system.

Before starting, make sure you have a **stable and fast Internet connection** (via Wi-Fi or Ethernet), as the setup process will download and install important updates.

> [!WARNING]  
> ⚠️ **Do not power off or restart the system during the update process.**  
> Interrupting installation may cause system damage or data corruption.

---

#### Step 1. Connect Your Peripherals

1. Connect your **keyboard** and **mouse** via USB or Bluetooth.  
2. Connect a **display** to the system.  
3. If using a **wired network**, plug in the Ethernet cable.  
4. Power on the system.

  <img alt="GX10 Setup 1" src="https://github.com/user-attachments/assets/b7ca0bf1-99bb-4c5e-9572-b20f9f2ed0a2" width="60%" />
  <img alt="GX10 Setup 2" src="https://github.com/user-attachments/assets/9798bf3a-85f0-4b38-922f-bcee69951b7f" width="60%" />

---

#### Step 2. Follow the On-Screen Setup Wizard

##### 1. Language & Time Zone  
Select your preferred **language** and **time zone**.

<img alt="Language and Time Zone" src="https://github.com/user-attachments/assets/eeb8a25f-92ef-44b0-a44c-19d28e288e14" width="60%" />

##### 2. Keyboard Layout  
Choose your preferred **keyboard layout**.

<img alt="Keyboard Layout" src="https://github.com/user-attachments/assets/47c65e84-2978-43ae-bb33-76c0e93e7f9b" width="60%" />

##### 3. Terms and Conditions  
Review and **accept the terms and conditions** to proceed.

<img alt="Terms and Conditions" src="https://github.com/user-attachments/assets/102c8183-cb51-4e87-849b-c702bd86cf9b" width="60%" />

##### 4. Create a User Account  
Set up your **username** and **password** for system access.

<img alt="User Account Creation" src="https://github.com/user-attachments/assets/e8cce542-6797-4860-9e05-ccce76167c8c" width="60%" />

##### 5. Information Sharing (Optional)  
Choose whether to **enable analytics and crash reporting**.  
You may skip this step if desired.

<img alt="Information Sharing" src="https://github.com/user-attachments/assets/a8400650-c8b0-4094-b2c8-2efef3169d61" width="60%" />

##### 6. Network Setup  
If not using Ethernet, select your **Wi-Fi network**.

- This step is skipped automatically if a working Ethernet connection is detected.

<img alt="Wi-Fi Selection" src="https://github.com/user-attachments/assets/ea5c9ea0-d9ae-4e30-9c0f-37b9b019d3c8" width="60%" />
<img alt="Wi-Fi List" src="https://github.com/user-attachments/assets/5e798105-ced5-4cc3-bce6-2ab819f584cc" width="60%" />

###### a. Wi-Fi Password  
Enter the password for your selected network.

<img alt="Wi-Fi Password" src="https://github.com/user-attachments/assets/ed04039e-f6d5-4d6b-bf58-de404ec99b2d" width="60%" />

###### b. Connecting to Network  
The system will connect to Wi-Fi network you selected.

<img alt="Joining Wi-Fi Network" src="https://github.com/user-attachments/assets/751ca191-7e7f-482a-aded-87ee9fe187b3" width="60%" />

#### 7. Software Download and Installation  
Once connected to the Internet, the system automatically downloads and installs the **firmware** as well as **complete software image**.

> [!IMPORTANT]  
> This process may take approximately 30 to 40 minutes, depending on the Internet connection speed, and may include one or more automatic restarts.

> [!CAUTION]  
> ⚠️ **Do not shut down or reboot** the system while installation is in progress.  
> Wait until the device reboots automatically.

<img alt="Software Installation 1" src="https://github.com/user-attachments/assets/cfe802be-7126-48ec-97e5-4b0990aff774" width="60%" />
<img alt="Software Installation 2" src="https://github.com/user-attachments/assets/3dcd8bae-f393-4f78-ac82-234aa2d49b42" width="60%" />
<img alt="Software Installation 3" src="https://github.com/user-attachments/assets/d7c99d15-f696-4c6b-861a-2309b6d102ad" width="60%" />
<img alt="Software Installation 4" src="https://github.com/user-attachments/assets/a3319e48-36cc-4016-8503-404cd307eb20" width="60%" />

#### 8. Installation Complete  
After installation is finished, the system will **reboot automatically** and be ready for normal use.
<img alt="Software Installation 5" src="https://github.com/user-attachments/assets/e51d9ac7-57ed-4724-bac9-341e0d6ef43f" width="60%" />

---

### ✅ You’re All Set!
Your ASUS Ascent GX10 is now configured and ready.

### Additional Resources
- This is based on [**DGX Spark User Guide**](https://docs.nvidia.com/dgx/dgx-spark/).
- Visit the [**NVIDIA Spark Developer Portal**](https://build.nvidia.com/spark) for the latest guides, tutorials, and updates.  
- Refer to the [**DGX Spark Release Notes**](https://docs.nvidia.com/dgx/dgx-spark/release-notes.html#spark-release-notes) for information about the latest software updates and features.
- See [**Known Issues**](https://docs.nvidia.com/dgx/dgx-spark/known-issues.html#spark-known-issues) for troubleshooting common problems.

## How to Re-install NVIDIA DGX OS for the ASUS Ascent GX10 

This process for the ASUS Ascent GX10 allows you to re-install the operating system. This process is useful when dealing with system corruption, fatal configuration errors, or other issues that prevent normal system operation.

Before beginning the process, ensure you have the following:

* A USB flash drive with 16GB or larger capacity
* A keyboard and display connected to your ASUS Ascent GX10
* Access to download the DGX OS ISO image file for the ASUS Ascent GX10 from [ASUS Product Support For ASUS Ascent GX10](https://www.asus.com/networking-iot-servers/desktop-ai-supercomputer/ultra-small-ai-supercomputers/asus-ascent-gx10/helpdesk_download?model2Name=ASUS-Ascent-GX10)

---

### Step 1. Obtaining the NVIDIA DGX OS ISO Image File for the ASUS Ascent GX10 

1. Please visit [ASUS Product Support For ASUS Ascent GX10](https://www.asus.com/networking-iot-servers/desktop-ai-supercomputer/ultra-small-ai-supercomputers/asus-ascent-gx10/helpdesk_download?model2Name=ASUS-Ascent-GX10) to download NVIDIA DGX OS ISO file for ASUS Ascent GX10.
2. Download the corresponding NVIDIA DGX OS ISO image file for ASUS Ascent GX10 and save it to your local disk.
3. Uncompress the downloaded file and use the tool such as the md5sum command to print the MD5 hash and compare it with the value for this ISO image file to make sure the file integrity. 

---

### Step 2. Creating a USB flash drive with NVIDIA DGX OS ISO image file for the ASUS Ascent GX10

1. After obtaining the NVIDIA DGX OS ISO image file for the ASUS Ascent GX10, create a bootable installation medium, such as a USB flash drive, that contains the image.
2. On Linux, you can use the dd command. On Windows, you can use software such as Akeo Rufus or balenaEtcher. 

---

### Step 3. Booting the ASUS Ascent GX10 from the USB Flash Drive

1. Disconnect any external storage devices from the ASUS Ascent GX10.
2. Connect the USB drive containing the OS image to one of the USB ports on your ASUS Ascent GX10.
3. Connect a monitor and keyboard directly to the ASUS Ascent GX10. 
4. If your ASUS Ascent GX10 is powered off, boot the device into UEFI settings by holding down the <kbd>Del</kbd>key immediately after powering on the device.
5. Use the keys to select “Boot” and change the Boot Option #1 to USB drive and then select the “Save Changes & Reset” in UEFI settings.
<img src="https://github.com/user-attachments/assets/8c86a953-7018-42a6-a3b3-db583afe8909" width="60%" />
<img src="https://github.com/user-attachments/assets/fdabf9e8-439c-4d78-9586-10913ae3c223" width="60%" />
<img src="https://github.com/user-attachments/assets/e7ac06a9-02be-493d-858b-ca167a266d66" width="60%" />
<img src="https://github.com/user-attachments/assets/8cd2fb2a-03e1-4621-9838-cfb938970f5e" width="60%" />

6. The device will reboot using the USB drive - follow the on-screen steps to re-install the OS on the device’s SSD.

---

### Step 4. Installing DGX OS for the ASUS Ascent GX10

1. When the system boots up, select **DGX Spark Installation Options** from the GRUB menu.
<img src="https://github.com/user-attachments/assets/1ba8e381-36a5-41f6-ba53-34471c016e36" width="60%" />
<img src="https://github.com/user-attachments/assets/28f1fd04-52ba-4f04-aa53-dc26f5f3b852" width="60%" />

2. Then, select the option **Install DGX OS X.Y.Z for DGX Spark** and the installation process will start. (Here X.Y.Z is the version.) This will take a while.
<img src="https://github.com/user-attachments/assets/35755c73-4f94-4558-9f9c-e0daccd5a498" width="60%" />
<img src="https://github.com/user-attachments/assets/7c258499-d483-4cac-8066-7cacc373bb84" width="60%" />
<img src="https://github.com/user-attachments/assets/796391cd-05c8-4e91-83f2-24e02749764f" width="60%" />
<img src="https://github.com/user-attachments/assets/40ad3df3-d802-4ef4-81f2-7f2a724a7a51" width="60%" />

3. Once the installation is completed, the device will be rebooted, and you will see the Get Started screen.
<img src="https://github.com/user-attachments/assets/116bb1e6-aee0-4d89-b7b3-f1da79f13bef" width="60%" />
<img src="https://github.com/user-attachments/assets/0a317683-7ce4-429c-b217-58112ec4feeb" width="60%" />
<img src="https://github.com/user-attachments/assets/17771b9a-0fbf-42b1-a25e-b4fdeb9213b2" width="60%" />

4. Please following [Initial Setup](#initial-setup) to complete the process.