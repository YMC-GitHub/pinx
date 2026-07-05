```markdown
# pinx

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20WSL-0078D4.svg)](https://learn.microsoft.com/en-us/windows/wsl/)

> 🌐 WSL Network Tool - Easily manage and test WSL network configurations

## 📖 Introduction

`pinx` is a lightweight WSL network management tool designed specifically for **WSL (Windows Subsystem for Linux)** environments. It quickly retrieves WSL IP addresses, tests network connectivity, displays routing table information, and helps you rapidly diagnose and resolve WSL network issues.

### ✨ Core Features

- 🌐 **IP Retrieval** - Quickly obtain your WSL IP address
- 📡 **Connectivity Testing** - Automatic ping tests to common network addresses
- 🗺️ **Route Display** - Show current routing table information
- 📊 **Test Summary** - Intelligent network status analysis with diagnostic suggestions
- 🎯 **Flexible Configuration** - Support for showing/hiding route tables and test summaries
- 📦 **Single Binary** - No external dependencies, single executable file
- 🌈 **User-Friendly Output** - Colorful emoji logging for clear operational status

## 📥 Installation

Download the binary for your platform from the [Releases](https://github.com/ymc-github/pinx/releases) page:

```bash
# Download the latest version
wget https://github.com/ymc-github/pinx/releases/latest/download/pinx-linux-amd64 -O pinx

# Add execute permission
chmod +x pinx

# Move to system path
sudo mv pinx /usr/local/bin/
```

## 🚀 Quick Start

### Basic Usage

```bash
# Execute directly in terminal (runs full test)
pinx
```

### Example Output

```
====================================================================================================
                                     pinx - WSL Network Tool                                    
====================================================================================================
----------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------------------
                                            WSL Network Info
----------------------------------------------------------------------------------------------------

  🌐 WSL IP Address: 172.18.208.1

----------------------------------------------------------------------------------------------------
                                            Network Connectivity Test
----------------------------------------------------------------------------------------------------

  ✅ Local Loopback (127.0.0.1)
  ✅ Gateway (172.18.208.1)
  ✅ Google DNS (8.8.8.8)
  ✅ Baidu (www.baidu.com)

----------------------------------------------------------------------------------------------------
                                            Routing Table
----------------------------------------------------------------------------------------------------

  default via 172.18.208.1 dev eth0
  172.18.208.0/20 dev eth0 proto kernel scope link src 172.18.208.1

----------------------------------------------------------------------------------------------------
                                            Test Summary
----------------------------------------------------------------------------------------------------

  📊 Test Results: 4/4 passed
  📈 Success Rate: 100.0%
  ✅ All tests passed! Network configuration is normal ✅

----------------------------------------------------------------------------------------------------
```

## 📖 Command Options

```bash
pinx [command] [options]
```

### Commands

| Command | Short | Description |
|---------|-------|-------------|
| `help` | `h` | Display help information |
| `version` | `v` | Display version information |

### Options

| Option | Description |
|--------|-------------|
| `--help`, `-h` | Display help information |
| `--version`, `-v` | Display version information |
| `--show-route` | Display routing table information (enabled by default) |
| `--show-analyze` | Display test summary (enabled by default) |
| `--no-route` | Do not display routing table information |
| `--no-analyze` | Do not display test summary |

### Usage Examples

```bash
# 1. Normal execution - display all information
pinx

# 2. Do not display routing table
pinx --no-route

# 3. Do not display test summary
pinx --no-analyze

# 4. Show only IP and ping results (minimal mode)
pinx --no-route --no-analyze

# 5. View help
pinx help
# or
pinx -h

# 6. View version
pinx version
# or
pinx -v
```

## 🔧 Feature Details

### 1. WSL IP Retrieval

Automatically retrieves the WSL instance IP address, supporting:
- WSL1 and WSL2
- Multi-network interface environments
- Dynamic IP changes

### 2. Network Connectivity Testing

Automatically tests the following network addresses:
- Local Loopback (127.0.0.1)
- WSL Gateway
- Google DNS (8.8.8.8)
- Baidu (www.baidu.com)

### 3. Routing Table Display

Displays the current system routing table information to help diagnose network configuration issues.

### 4. Intelligent Diagnosis

Automatically analyzes network status based on test results:
- ✅ **All Passed** - Network configuration is normal
- ⚠️ **Partial Failure** - Network is basically available, but configuration issues may exist
- ❌ **Multiple Failures** - Network configuration is abnormal and needs inspection

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

## 📞 Contact & Support

- **Project Repository**: [https://github.com/ymc-github/pinx](https://github.com/ymc-github/pinx)
- **Issue Tracker**: [Issues](https://github.com/ymc-github/pinx/issues)
- **Discussions**: [Discussions](https://github.com/ymc-github/pinx/discussions)
