# Welcome to the **ASUS Ascent GX10** Wiki

## Release Notes
- 7.2.3-3-20251007074705
    - First NVIDIA DGX OS ISO image file release for the ASUS Ascent GX10 based on DGXOS-7.2.3-2025-10-04-06-28-28-arm64.iso.

## Known Issues
This topic provides a summary of known issues with ASUS Ascent GX10 systems.

### Subject: Advisory Regarding Duplicate SSH Host Keys on ASUS Ascent GX10

#### Issue Description:
It has been identified that current ASUS Ascent GX10 units were deployed with a system image containing pre-generated SSH host keys. Consequently, all affected devices currently share identical cryptographic identities, posing a potential security risk (e.g., Man-in-the-Middle attacks).

#### Remediation:
To resolve this, you could refer to [Reinstall NVIDIA DGX OS for the ASUS Ascent GX10](Reinstall-NVIDIA-DGX-OS-for-the-ASUS-Ascent-GX10#reinstall-nvidia-dgx-os-for-the-asus-ascent-gx10) to reinstall OS to get a completely new system or execute the following command on all affected units to purge the compromise keys and force the OpenSSH server to regenerate unique key pairs.

```bash
sudo rm /etc/ssh/ssh_host_* && sudo dpkg-reconfigure openssh-server
```

#### Resolution Plan:
The manufacturing provisioning process has been updated. All future production batches of the ASUS Ascent GX10 will be shipped with a revised OS image that generates unique SSH keys upon first boot.

### Subject: Docker can not work on ASUS Ascent GX10

#### Issue Description:
It has been identified that Docker can not work with current ASUS Ascent GX10 units.

#### Remediation:
To resolve this, you could refer to [Reinstall NVIDIA DGX OS for the ASUS Ascent GX10](Reinstall-NVIDIA-DGX-OS-for-the-ASUS-Ascent-GX10#reinstall-nvidia-dgx-os-for-the-asus-ascent-gx10) to reinstall OS to get a completely new system or execute the following command on all affected units to purge the corrupted data and force the Docker to regenerate the new data.

```bash
sudo systemctl stop docker.service
sudo rm -rf /var/lib/docker/buildkit
sudo systemctl start docker.service
```

#### Resolution Plan:
The manufacturing provisioning process has been updated. All future production batches of the ASUS Ascent GX10 will ship with a revised OS image that allows Docker to function.

## Additional Resources
- This is based on [**DGX Spark User Guide**](https://docs.nvidia.com/dgx/dgx-spark/).
- Visit the [**NVIDIA Spark Developer Portal**](https://build.nvidia.com/spark) for the latest guides, tutorials, and updates.  
- Refer to the [**DGX Spark Release Notes**](https://docs.nvidia.com/dgx/dgx-spark/release-notes.html#spark-release-notes) for information about the latest software updates and features.
- See [**Known Issues**](https://docs.nvidia.com/dgx/dgx-spark/known-issues.html#spark-known-issues) for troubleshooting common problems.