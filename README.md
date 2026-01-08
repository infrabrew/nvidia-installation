# NVIDIA Driver Installation Scripts

Automated installation scripts for NVIDIA graphics drivers and CUDA on Linux systems.

## Overview

This repository provides tools to simplify the installation of NVIDIA drivers on various Linux distributions. The scripts handle dependency installation, driver download, system preparation, and installation verification.

## Repository Contents

- **install_nvidia_driver.sh** - Main interactive installation script supporting Ubuntu, Debian, Fedora, and CentOS
- **nvidia-content.ini** - Configuration file with NVIDIA driver and CUDA URLs for RHEL-based systems

## Features

- **Automatic Distribution Detection** - Identifies your Linux distribution and version
- **Dependency Management** - Installs required build tools, DKMS, and kernel headers
- **Driver Detection** - Checks for existing NVIDIA driver installations
- **Nouveau Blacklisting** - Automatically disables the open-source Nouveau driver to prevent conflicts
- **Installation Verification** - Confirms successful installation using nvidia-smi and kernel module checks
- **Multi-Distribution Support** - Works with Ubuntu, Debian, Fedora, CentOS, and other common distributions

## Prerequisites

- Root or sudo access
- Active internet connection for downloading drivers and dependencies
- Basic familiarity with the Linux command line
- TTY access (for manual driver installation step)

## Installation Instructions

### Method 1: Interactive Installation (Recommended)

1. **Clone or download this repository:**
   ```bash
   git clone https://github.com/infrabrew/nvidia-installation.git
   cd nvidia-installation
   ```

2. **Make the script executable:**
   ```bash
   chmod +x install_nvidia_driver.sh
   ```

3. **Run the installation script:**
   ```bash
   sudo ./install_nvidia_driver.sh
   ```

4. **Follow the on-screen prompts:**
   - The script will detect your distribution and install dependencies
   - You'll be prompted to provide a direct download URL for the NVIDIA driver
   - If the Nouveau driver is loaded, the script will blacklist it and prompt you to reboot
   - After rebooting, re-run the script to continue

5. **Manual installation step (required):**
   - The script will prepare the driver file and provide instructions
   - You must switch to a TTY (Ctrl+Alt+F3) and run the installer manually
   - Follow the detailed on-screen instructions provided by the script

6. **Verify installation:**
   - After completing the manual installation, the script will verify the driver
   - Run `nvidia-smi` to confirm the driver is working

### Method 2: Using Configuration File

The `nvidia-content.ini` file can be sourced in custom scripts for RHEL-based installations:

```bash
source nvidia-content.ini
# Variables are now available: DRIVER_NVIDIA_URL, CUDA_NVIDIA_URL, etc.
```

## Supported Distributions

- **Ubuntu** (all versions)
- **Debian** (all versions)
- **Fedora** (recent versions)
- **CentOS / RHEL** (7.x and 8.x)
- **Other distributions** (with manual dependency installation)

## Finding NVIDIA Driver URLs

1. Visit the [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx) page
2. Select your GPU model and operating system
3. Download the driver or copy the download link
4. For .run files, use the direct download URL when prompted by the script

Example driver URLs:
- **Data Center / Tesla**: `https://us.download.nvidia.com/tesla/[VERSION]/NVIDIA-Linux-x86_64-[VERSION].run`
- **GeForce / Gaming**: `https://us.download.nvidia.com/XFree86/Linux-x86_64/[VERSION]/NVIDIA-Linux-x86_64-[VERSION].run`

## Troubleshooting

### Nouveau Driver Still Loaded

If the Nouveau driver is still active after blacklisting:

**Ubuntu/Debian:**
```bash
sudo update-initramfs -u
sudo reboot
```

**Fedora/CentOS/RHEL:**
```bash
sudo dracut --force
sudo reboot
```

### NVIDIA Driver Not Loading

1. **Check Secure Boot status:**
   ```bash
   mokutil --sb-state
   ```
   If Secure Boot is enabled, you may need to disable it in BIOS or sign the NVIDIA kernel modules.

2. **Check installation logs:**
   ```bash
   cat /var/log/nvidia-installer.log
   ```

3. **Verify kernel modules:**
   ```bash
   lsmod | grep nvidia
   dmesg | grep -i nvidia
   ```

### Installation Failed

- Ensure all dependencies are installed
- Verify you're running from a TTY without an active X session
- Check that the downloaded driver file matches your system architecture (x86_64, aarch64, etc.)
- Consult `/var/log/nvidia-installer.log` for detailed error messages

### Display Manager Won't Start

If your display manager fails to start after installation:

1. Check Xorg logs:
   ```bash
   cat /var/log/Xorg.0.log
   ```

2. Try reconfiguring X:
   ```bash
   sudo nvidia-xconfig
   ```

3. Restart the display manager:
   ```bash
   # For GDM (GNOME)
   sudo systemctl restart gdm

   # For LightDM (XFCE, LXDE)
   sudo systemctl restart lightdm

   # For SDDM (KDE)
   sudo systemctl restart sddm
   ```

## Important Notes

- **Backup Your System**: Always create a backup or system snapshot before installing graphics drivers
- **Kernel Updates**: After kernel updates, you may need to rebuild DKMS modules or reinstall the driver
- **X Server**: The NVIDIA driver installer must run from a TTY without an active graphical session
- **Secure Boot**: May require disabling Secure Boot or signing the kernel modules
- **Hybrid Graphics**: Laptops with hybrid graphics (Intel + NVIDIA) may require additional configuration

## Post-Installation

### Verify Driver Installation

```bash
# Check driver version
nvidia-smi

# Check loaded kernel modules
lsmod | grep nvidia

# Verify OpenGL support
glxinfo | grep -i nvidia
```

### Install CUDA Toolkit (Optional)

After installing the NVIDIA driver, you can install the CUDA toolkit:

```bash
# Download from: https://developer.nvidia.com/cuda-downloads
# Or use the URL from nvidia-content.ini for RHEL systems
```

### Configure NVIDIA Settings

```bash
# Launch NVIDIA Settings GUI (if in desktop environment)
nvidia-settings

# Or configure via command line
nvidia-xconfig
```

## Uninstalling NVIDIA Drivers

If you need to remove the NVIDIA drivers:

```bash
# Run the NVIDIA uninstaller
sudo nvidia-uninstall

# Or if installed via package manager
sudo apt remove --purge nvidia-*  # Ubuntu/Debian
sudo dnf remove nvidia-*           # Fedora
sudo yum remove nvidia-*           # CentOS/RHEL
```

## Configuration Variables (nvidia-content.ini)

The configuration file provides these variables for RHEL-based systems:

- `DRIVER_NVIDIA_URL` - NVIDIA driver RPM download URL
- `CUDA_NVIDIA_URL` - CUDA toolkit RPM download URL
- `nvidia_driver_rpm` - Extracted driver RPM filename
- `cuda_nvidia_rpm` - Extracted CUDA RPM filename
- `OS_NAME` - Detected OS name from redhat-release
- `OS_VERSION` - Detected OS version
- Package manager commands: `install`, `remove`, `update`, `module`

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for:

- Support for additional Linux distributions
- Bug fixes and improvements
- Enhanced error handling
- Documentation updates

## License

This project is provided as-is for educational and automation purposes. NVIDIA drivers and CUDA are subject to NVIDIA's license agreements.

## Resources

- [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx)
- [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)
- [NVIDIA Installation Guide for Linux](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)
- [NVIDIA Developer Documentation](https://docs.nvidia.com/)

## Changelog

### Version 1.1 (Latest)
- Fixed incomplete case statements in distribution detection
- Fixed syntax errors in nvidia-content.ini
- Added proper command substitution syntax
- Renamed variables to follow bash naming conventions (removed hyphens)
- Added shebang and comments to configuration file
- Improved README with comprehensive documentation

### Version 1.0
- Initial release with basic installation functionality
- Support for Ubuntu, Debian, Fedora, and CentOS
- Interactive driver download and installation
- Nouveau driver blacklisting
- Installation verification

## Support

For issues specific to these scripts, please open an issue on GitHub.

For NVIDIA driver support, consult:
- [NVIDIA Support](https://www.nvidia.com/en-us/support/)
- [NVIDIA Developer Forums](https://forums.developer.nvidia.com/)
