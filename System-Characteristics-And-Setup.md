
# Hardware
All the code in this repo was ran in the system below:
* **Asus Zephyrus G14 (2020)**:
    - CPU: AMD Ryzen 9 4900HS
    - GPU: NVIDIA GeForce RTX 2060 with Maz-Q Design
    - RAM: 16 GB

Using  the following depth sensor:
* Intel RealSense D435i

# Software
These are the software versions ran in the system:
* **Ubuntu**: 20.04.2 LTS installed as partition with >100 GB.  (**Strongly** consider even more space, it runs out quickly)
* **Docker**: 20.10.5 with GPU Capabilities

# Setup

## Ubuntu 20.04

1. Download the Ubuntu 20.04 Image [here](https://ubuntu.com/download/desktop/thank-you?version=20.04.2.0&architecture=amd64).
2. If on windows, follow this [guide](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows#1-overview) to create a Bootable USB drive.
3. Connect the computer to the internet and be sure to select the `Download and install third party software`. Follow the installation wizard. In my case it was fairly straight forward. Ubuntu detected windows, and everything installed correctly.
4. My computer had a secure BIOS. Ubuntu also detected this, and in the first reboot I had to enroll a key. If prompted **DO NOT** continue, **ENROLL THE KEY FIRST**. Otherwise, docker will not have access to the GPU.

## Verify Nvidia driver
1. Search for `Update` and open the purple icon. 
2. Click on `Additional Drivers`.
3. Verify that a driver by nvidia is being used.
4. If not update the system:
    1. Search for `Update` and open the grey icon.
    2. Install updates
5. After rebooting verify that the nvidia driver is being used. If not, select it and wait for the process to finish.

## Docker
1. Follow the Ubuntu section of this nvidia [Nvidia](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
 guide. 

That's it! That is the wonder of using docker 😉.






