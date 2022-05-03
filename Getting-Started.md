This document outlines the process for installing everything from scratch.

## Linux .NET Installation

Though this project supports everywhere that .NET (Core) is supported, this section outlines steps for **Ubuntu 22.04 LTE**. It's recommended to use the official [Microsoft Install .NET on Linux](https://docs.microsoft.com/en-us/dotnet/core/install/linux) guide.

If this is a new Ubuntu VM on Virtual Box, don't forget to install the extensions `$ sudo apt install virtualbox-ext-pack`

Before getting started, make sure your system has the latest updates.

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

1. Open Visual Studio
2. Install VS Linux Debugger
  * Search for "VS Linux Debugger"
  * Or, download manually from [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=SuessLabs.VSLinuxDebugger)
3. 

## Configure the Extension

1. Get your remote machine's IP
    * `$ ifconfig`
2. 