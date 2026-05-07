# Infernon OS

Infernon OS is a custom experimental operating system built for learning, research, and low-level systems programming. The project explores core operating system concepts such as kernel development, memory management, process scheduling, file systems, and hardware communication.

---

## 🚀 Features

- Custom Bootloader Support
- Kernel Development
- Memory Management
- Process Scheduling
- Basic File System
- Command Line Interface (CLI)
- Keyboard Input Handling
- Screen Output Driver
- Interrupt Handling
- Modular System Architecture

---

## 🛠 Technologies Used

- C
- C++
- Assembly Language (x86)
- NASM
- GCC Cross Compiler
- GRUB Bootloader
- QEMU / VirtualBox

---

## 📂 Project Structure

```bash
Infernon-OS/
│
├── boot/
│   └── boot.asm
│
├── kernel/
│   ├── kernel.cpp
│   ├── memory.cpp
│   ├── scheduler.cpp
│   └── interrupts.cpp
│
├── drivers/
│   ├── keyboard.cpp
│   └── screen.cpp
│
├── include/
│
├── build/
│
├── Makefile
└── README.md
```

---

## ⚡ Getting Started

### Prerequisites

Install the following tools before building the project:

- GCC Cross Compiler
- NASM
- GRUB
- QEMU or VirtualBox
- Make

---

## 🔧 Build Instructions

Clone the repository:

```bash
git clone https://github.com/your-username/infernon-os.git
cd infernon-os
```

Build the operating system:

```bash
make
```

Run using QEMU:

```bash
qemu-system-x86_64 -kernel build/infernon.bin
```

---

## 🎯 Project Goals

The purpose of Infernon OS is to:

- Learn operating system internals
- Understand kernel architecture
- Explore hardware-level programming
- Practice systems programming
- Build a fully functional OS from scratch

---

## 📸 Screenshots

Add screenshots of your OS here.

```md
![Infernon OS Screenshot](screenshots/demo.png)
```

---

## 📚 Learning Topics Covered

- Boot Process
- Kernel Design
- Memory Allocation
- Interrupts & ISR
- Device Drivers
- Process Management
- File Systems
- CPU Architecture

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Submit a pull request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed by Maks Man

---

## ⭐ Support

If you like this project, consider giving it a star on GitHub.
