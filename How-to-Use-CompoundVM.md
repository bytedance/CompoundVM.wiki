# How to Use CompoundVM

CompoundVM is an optimized JDK (Java Development Kit) developed by ByteDance for enhanced compatibility and performance. This guide provides instructions on how to install, configure, and run Java applications using CompoundVM.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Modes of Use](#modes-of-use)
- [Configuration](#configuration)
- [Running Java Applications](#running-java-applications)
- [Advanced Usage](#advanced-usage)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Support](#support)

---

## Installation

### Prerequisites

- Supported OS: Linux (x64 and aarch64)
- Minimum Java version: JDK 8 (jdk8u372)
- Sufficient permissions to install software

### Download

Visit the [CompoundVM Releases](https://github.com/bytedance/CompoundVM/releases) page. The latest release is **CompoundVM 8.0.2** (tag: `cvm-8.0.2`).  
Binary files available:
- `CompoundVM_8.0.2_linux_x64.tar.gz` (Bundled JDK 8 with JVM 17 enabled)
- `CompoundVM_8.0.2_linux_aarch64.tar.gz` (Bundled JDK 8 for aarch64)
- `CompoundVM_8.0.2_jvm_patch_linux_x64.tar.gz` (Performance pack for existing JDK 8, x64)
- `CompoundVM_8.0.2_jvm_patch_linux_aarch64.tar.gz` (Performance pack for existing JDK 8, aarch64)

### Installation Options

**Option 1: Use Bundled JDK 8 with JVM 17**

Extract the archive and set up JAVA_HOME:

```bash
tar -xzvf CompoundVM_8.0.2_linux_x64.tar.gz
export JAVA_HOME=$(pwd)/CompoundVM_8.0.2_linux_x64
export PATH=$JAVA_HOME/bin:$PATH
```

**Option 2: Patch Your Existing JDK 8**

Extract the patch into your JDK 8 directory:

```bash
tar xzf CompoundVM_8.0.2_jvm_patch_linux_x64.tar.gz -C /path/to/jdk8
```

---

## Quick Start

CompoundVM supports **two modes of operation**:

### 1. Standard Mode (JDK8 Compatible)

This mode behaves identically to standard JDK8.  
Example usage:

```bash
java -version
java -jar yourapp.jar
```

### 2. High Performance Mode (JDK8 + JVM17)

To enable the high-performance mode powered by JVM 17, **add `-server17` as the very first option** in your command.  
Example usage:

```bash
java -server17 -version
java -server17 -jar yourapp.jar
```

> The `-server17` option must come before all other options.

---

## Modes of Use

- **Standard Mode:**  
  No special options required. Fully compatible with JDK8 applications.

- **High Performance Mode:**  
  Add `-server17` as the first argument to enable JVM 17 features and optimizations on top of JDK8.

---

## Configuration

CompoundVM supports standard JVM options as well as additional performance features.

- **JVM Options Example (Standard Mode):**
  ```bash
  java -Xmx2G -Xms512M -XX:+UseG1GC MyApp
  ```
- **JVM Options Example (High Performance Mode):**
  ```bash
  java -server17 -Xmx2G -Xms512M -XX:+UseG1GC MyApp
  ```

Refer to the [Configuration Guide](link-to-configuration-guide) for more options.

---

## Running Java Applications

CompoundVM is designed to be compatible with most Java applications. Use it as a drop-in replacement for your current JDK.

- **Run a JAR file (Standard Mode):**
  ```bash
  java -jar yourapp.jar
  ```

- **Run a JAR file (High Performance Mode):**
  ```bash
  java -server17 -jar yourapp.jar
  ```

- **Run a class file:**
  ```bash
  java com.example.Main
  ```
  Or in high performance mode:
  ```bash
  java -server17 com.example.Main
  ```

---

## Advanced Usage

- **Build Tools Integration:**  
  Set `JAVA_HOME` in Maven, Gradle, or other tools to the CompoundVM directory.

- **Native Libraries:**  
  CompoundVM can load native libraries written in C, C++, and Assembly.

---

## Troubleshooting

- If `java -version` does not show CompoundVM, check that `JAVA_HOME` and `PATH` are set correctly.
- For runtime errors, review the [Issues](https://github.com/bytedance/CompoundVM/issues) page.

---

## FAQ

**Q: Is CompoundVM compatible with standard Java applications?**  
A: Yes, CompoundVM aims for high compatibility with the official JDK.

**Q: How do I update CompoundVM?**  
A: Download the latest release and repeat the installation steps.

**Q: How do I enable high performance mode?**  
A: Add `-server17` as the first option in your `java` command.

---

## Support

- [GitHub Issues](https://github.com/bytedance/CompoundVM/issues)
- [Discussion Forum](link-to-discussion-forum)
- [Contact Maintainers](link-to-contact-info)

---

> For more details, refer to the [official documentation](link-to-official-docs).