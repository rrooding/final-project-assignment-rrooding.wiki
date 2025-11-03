# Overview

This page provide's an overview of rrooding's contribution to the AESD Final Project

# Video Outline

See [https://youtube.com/shorts/EeIdRbHeGTA](https://youtube.com/shorts/EeIdRbHeGTA)

The video demonstrates:

* Raspberry Pi hardware with OpenSprinkler Pi (OSPi) board and USB drive connected
* Navigating to the OSPi web interface from a browser
* Activating a sprinkler zone and confirming real-time control

## Challenges

My most difficult challenges when implementing this project were:

* Integrating USB hot-plug detection and auto-mounting in a minimal embedded environment
* Modifying OSPi firmware to safely handle configuration on removable media without data loss

## Lessons Learned

The most important topics I learned from this project were:

* How to use Buildroot to create tailored, minimal Linux systems for embedded hardware
* The value of read-only filesystems for improving SD card longevity in remote deployments
* Practical techniques for extending open-source firmware with custom I/O and storage logic