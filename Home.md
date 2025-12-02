# Welcome to the **ASUS Ascent GX10** Wiki

## Release Notes
- 7.2.3-3-20251007074705
    - First NVIDIA DGX OS ISO image file release for the ASUS Ascent GX10 based on DGXOS-7.2.3-2025-10-04-06-28-28-arm64.iso.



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