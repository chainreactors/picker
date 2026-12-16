---
title: Detection Engineering with the Windows Sandbox
url: https://rastamouse.me/detection-engineering-wsb/
source: Rasta Mouse
date: 2026-12-15
fetch_date: 2026-12-16T13:05:48.430768
---

# Detection Engineering with the Windows Sandbox

[Rasta Mouse](https://rastamouse.me)

* [Home](https://rastamouse.me/)

15 Dec 2026

2 min read

# Detection Engineering with the Windows Sandbox

The [Windows Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/) is a temporary desktop environment that lets you run untrusted apps and open sketchy files in isolation from your main computer.

Installation is very straight-forward with just a single command:

```
Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -All -Online
```

Run the sandbox for the first time by finding **Windows Sandbox** in the start menu.

![](https://storage.ghost.io/c/36/91/36918caa-651a-469a-9d4d-1ba06e2217bf/content/images/2026/12/image.png)

default sandbox

The default sandbox you get is barebones but you can configure the environment using `.wsb` files, which are written in XML.

[Use and configure Windows Sandbox

Use and configure Windows Sandbox

![](https://storage.ghost.io/c/36/91/36918caa-651a-469a-9d4d-1ba06e2217bf/content/images/icon/favicon-6e2af342-9127-4fc3-81ae-a30c9245ca3b.ico)Microsoft Learnofficedocspr5

![](https://storage.ghost.io/c/36/91/36918caa-651a-469a-9d4d-1ba06e2217bf/content/images/thumbnail/open-graph-image-049fa645-80aa-45a3-b538-b9e10c46968b.png)](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file)

You can enable or disable networking, map shared folders with read/write or just read access, and run commands automatically when the sandbox starts.

The following example creates a sandbox with default networking, mounts the `C:\Tools\WSB` folder from the host as `C:\wsb` inside the sandbox, and runs the `install.cmd` script after it starts.

```
<Configuration>
  <ProtectedClient>Enable</ProtectedClient>
  <Networking>Default</Networking>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\Tools\WSB</HostFolder>
      <SandboxFolder>C:\wsb</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>c:\wsb\install.cmd</Command>
  </LogonCommand>
</Configuration>
```

demo.wsb

My script simply installs Sysmon and the Elastic EDR agent:

```
REM Install Sysmon
c:\wsb\sysinternals\sysmon64.exe -i c:\wsb\sysmon-config.xml -accepteula

REM Install Elastic Agent
c:\wsb\elastic-agent\elastic-agent.exe install --url=https://172.28.196.19:8220 --insecure --enrollment-token=SkdEY2VxSUI4TWJmaWFtSV9xblM6N1Z3OWxZSzRiR3g5RkRnbEhFdG5YZw== --force
```

install.cmd

💡

The WSB shares networking with Hyper-V's Internal virtual network. In my case, I have [Elastic](https://github.com/peasead/elastic-container) running in a Docker container on top of Hyper-V, which the WSB is able to access when networking is enabled.

Launch the sandbox by running `demo.wsb` from a command prompt or just double-clicking the file in Explorer. Soon after the sandbox starts, you will see Sysmon running and the agent enrollment in Fleet.

![](https://storage.ghost.io/c/36/91/36918caa-651a-469a-9d4d-1ba06e2217bf/content/images/2026/12/image-2.png)

sysmon64 in Task Manager

![](https://storage.ghost.io/c/36/91/36918caa-651a-469a-9d4d-1ba06e2217bf/content/images/2026/12/image-1.png)

Agent enrollment in Fleet

Obviously, you are free to install any other monitoring software or tooling that you like. Just copy the files to the directory being mounted into the sandbox and add a line to your installation script to install it.

You can then run your test case, such as my [Atomic BOF](https://github.com/rasta-mouse/atomic-bofs) harness, collect the logs/alerts that get generated, and use them to build your detections.

### Published by:

[![Rasta Mouse](https://www.gravatar.com/avatar/2b44f5ca5458931c49e1fa57da6705c1?s=250&r=x&d=mp)](/author/rasta/ "Rasta Mouse")

Rasta Mouse © 2026

* [Sign up](#/portal/)

[Powered by Ghost](https://ghost.org/)