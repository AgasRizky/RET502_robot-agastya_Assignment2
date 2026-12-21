# RET502 Robot Agastya - Assignment 2

Repository ini dibuat untuk memenuhi Assignment 2 mata kuliah RET502
dengan menerapkan Version Control System dan Continuous Integration
pada pengembangan proyek robotika.

## Project Overview

Proyek ini mengimplementasikan sistem kontrol PID sederhana menggunakan
Python sebagai dasar pengembangan dan pengujian algoritma kendali robot.

Implementasi mencakup kontrol Proportional, Integral, dan Derivative (PID),
simulasi kecepatan motor, serta mekanisme Anti-Windup menggunakan
Conditional Integration untuk mencegah akumulasi integral berlebihan
ketika output mencapai batas saturasi.

Proyek ini juga menerapkan unit testing menggunakan Python unittest
dan Continuous Integration melalui GitHub Actions.

## Repository Structure

- hardware/: Dokumentasi perangkat keras robot.
- firmware/: Dokumentasi firmware mikrokontroler.
- ros2_ws/: Workspace ROS 2.
- docker/: Konfigurasi lingkungan pengembangan.
- docs/: Dokumentasi proyek.
- tests/: Unit testing.
- .github/workflows/: Konfigurasi CI/CD.

## Technologies

- Ubuntu 24.04
- Python
- Git
- GitHub
- GitHub Actions

## Author

Agastya Ezaldi Rizky

