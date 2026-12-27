<h1 align="center">Aomei Backupper Network - Centralized Windows Backup Management on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Aomei Backupper Network - disk imaging, network deployment, bare metal restore, scheduled backups</i></p>

<p align="center"><img src="./assets/cover.png" alt="Aomei Backupper Network on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Get Started on Windows</h2>

<p align="center">
  <a href="https://manoj-xu.github.io/aomei-backupper-network/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A sysadmin at a mid-sized logistics firm, six years on Aomei Backupper Network, responsible for keeping around 140 Windows desktops imageable across three depots and rebuilding machines after drive failures or bad updates.

## Opening question

> Q: What does a normal day with Aomei Backupper Network look like for you?
​
Most days I don't touch it, which is the point. Scheduled backups run overnight, and I check the management console in the morning for failed tasks and new machines that joined without a client. When a machine dies, I boot it from the network and pull an image back.

## On the workflow

> Q: How do you start on a new machine or a new batch of machines?

I install the client from the console, push it to a subnet, then create a disk backup task in the Backup Wizard. I give it a name, pick full or incremental, and point it at the shared storage. New machines get the same task applied from a template so I'm not clicking through each one.

> Q: What do you do in the middle of the working session?

I watch the task monitor and the log view. If an incremental is running slow, it's usually the storage share, not the agent. I also use the Bootable Media Builder during the session to refresh the rescue USB and the PXE image whenever I change the Windows build or the network driver set.

> Q: How do you wrap up and deliver the result?

When a batch finishes, I open the image, check the restore point list, and mark the backups to keep. For deployments I export the image to the network path and add it to the PXE menu. Then I send a short note to the depot manager with the machine names and the restore point date.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Incremental backups | worth learning early |
| Full image frequency | weekly is enough |
| Bare metal restore | test it before you need it |
| PXE deploys | best kept at defaults |
| Retention rules | decide before the first backup |

## Closing question

> Q: What would you tell someone starting with Aomei Backupper Network today?

Set a retention rule on day one and test a bare metal restore on a spare machine in the first week. I've seen people build months of backups and never confirm the rescue media boots. Do the restore before the panic, not during it.

## Notes

Aomei Backupper Network is a product of AOMEI Technology. Windows is a trademark of Microsoft Corporation. Behaviour, client support, and feature availability can differ between product editions and releases.

<!-- m:559df85673 -->

