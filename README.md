# Hello World ESP-IDF Project

A minimal ESP-IDF demonstration project that prints "Hello World" to the serial console using FreeRTOS.

## Overview

This project serves as a starting template for ESP32 development using the ESP-IDF framework. It demonstrates:
- Basic ESP-IDF project structure
- FreeRTOS task creation
- Serial output via UART
- CMake-based build system

## Hardware Requirements

- **ESP32 Development Board** (any variant supported by ESP-IDF)
- USB cable for programming and serial communication
- Computer with ESP-IDF toolchain installed

## Software Requirements

- [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html) v4.4 or later
- Python 3.8+
- CMake 3.16+
- Ninja build system

## Supported Targets

| Chip | Supported |
|------|-----------|
| ESP32 | ✅ |
| ESP32-S2 | ✅ |
| ESP32-S3 | ✅ |
| ESP32-C2 | ✅ |
| ESP32-C3 | ✅ |
| ESP32-C5 | ✅ |
| ESP32-C6 | ✅ |
| ESP32-H2 | ✅ |
| Linux (host) | ✅ |

## Quick Start

### 1. Set Up ESP-IDF Environment

```bash
# Activate ESP-IDF environment
# On Windows:
%USERPROFILE%\esp\esp-idf\export.bat

# On Linux/Mac:
source $HOME/esp/esp-idf/export.sh
```

### 2. Configure the Project

```bash
# Navigate to project directory
cd hello_world

# Open configuration menu
idf.py menuconfig
```

### 3. Build the Project

```bash
idf.py build
```

### 4. Flash to Device

```bash
# Replace /dev/ttyUSB0 with your serial port
idf.py -p /dev/ttyUSB0 flash
```

### 5. Monitor Output

```bash
# View serial output (press Ctrl+] to exit)
idf.py -p /dev/ttyUSB0 monitor
```

Expected output:
```
Hello World!
I am a core 0
I am a core 1
```

## Project Structure

```
hello_world/
├── CMakeLists.txt           # Root CMake configuration
├── README.md                # This file
├── pytest_hello_world.py    # Automated test script
├── sdkconfig                # ESP-IDF configuration
├── sdkconfig.ci             # CI configuration
├── main/
│   ├── CMakeLists.txt      # Main component CMake
│   └── hello_world_main.c  # Application source code
├── build/                   # Build output (generated)
└── .vscode/                 # VSCode configuration
```

## Configuration

### Serial Port

Default UART0 is used for output. To change the port or baud rate:

```bash
idf.py menu# Navigateconfig
 to: Serial Flasher Config
```

### FreeRTOS Configuration

The project creates two FreeRTOS tasks (one per core). You can modify this in [`main/hello_world_main.c`](main/hello_world_main.c).

## Troubleshooting

### Flash Failure

- **Check USB connection**: Ensure the ESP32 is properly connected
- **Verify correct port**: Check Device Manager (Windows) or `/dev/ttyUSB*` (Linux/Mac)
- **Wrong baud rate**: Reduce download speed in `menuconfig` → `Serial Flasher Config`

### Monitor Issues

- **Garbled output**: Verify baud rate matches (default 115200)
- **No output**: Press the EN/RST button on the board
- **Permission denied**: Add user to dialout group (Linux): `sudo usermod -a -G dialout $USER`

### Build Errors

- **Missing ESP-IDF**: Ensure ESP-IDF is properly installed and sourced
- **Clean build**: Run `idf.py fullclean` then rebuild

## Technical Support

- [ESP-IDF Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/)
- [ESP32 Forum](https://esp32.com/)
- [GitHub Issues](https://github.com/espressif/esp-idf/issues)

## License

This project is part of ESP-IDF examples and is subject to ESP-IDF's licensing terms.

## Contributing

This is a template project. For modifications:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request
