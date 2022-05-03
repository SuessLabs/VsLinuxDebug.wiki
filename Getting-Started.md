This document outlines the process for installing everything from scratch.

Though this project supports everywhere that .NET (Core) is supported, this section outlines steps for **Ubuntu 22.04 LTE**. It's recommended to use the official [Microsoft Install .NET on Linux](https://docs.microsoft.com/en-us/dotnet/core/install/linux) guide.

If this is a new Ubuntu VM on Virtual Box, don't forget to install the extensions `$ sudo apt install virtualbox-ext-pack`

## Linux Configuration

Before getting started, make sure your system has the latest updates.

### Install OpenSSH Server

On your Linux machine install OpenSSH Server

```bash
sudo apt update
sudo apt install openssh-server
```

Now test your connection on Windows

```bash
ssh USERNAME@IPADDRESS
```

### Install .NET 6

Run the following commands to add the Microsoft package signing key to your list of trusted keys.

```bash
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
```

Next, install the SDK

```bash
sudo apt-get update; \
  sudo apt-get install -y apt-transport-https && \
  sudo apt-get update && \
  sudo apt-get install -y dotnet-sdk-6.0
```

For other .NET versions reference the table below

| .NET Version | DotNet-SDK-XX.XX |
|-|-|
| 6.0 | dotnet-sdk-6.0
| 5.0 | dotnet-sdk-5.0
| 3.1 | dotnet-sdk-3.1

## Install Extension

Alternatively, you can manually download it from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=SuessLabs.VSLinuxDebugger)

1. Open Visual Studio
2. Extensions > Manage Extensions
3. Search for "VS Linux Debugger"
4. Install and restart Visual Studio

## Configure the Extension

First, get your remote machine's IP (`$ ifconfig`)

1. Visual Studio > Tools > **Options**
2. Select, "**Linux Debugger**" from the treeview
3. Input the IP Address
4. Input the User Name
5. Input the Password
6. Click, OK
