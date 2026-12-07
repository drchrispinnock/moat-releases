<p align="center">
  <img src="moat.png" width="160" alt="Moat app icon: a white shield with castle battlements standing in blue water">
</p>

<h1 align="center">Moat</h1>

<p align="center"><b>We love SelfControl.app but want scheduling. So we did this.</b></p>

Moat is a website blocker for macOS that runs on a schedule. Tell it which sites distract you and when you want to work, and it blocks them in those hours. No need to remember to turn it on.

- **Schedules for every day:** different hours on weekdays, Saturdays and Sundays, or a schedule for each day. Overnight blocks work too.
- **Block lists:** group sites into lists like "Social" or "News", and choose which lists each block uses.
- **Breaks:** each block comes with a few short breaks (by default three 5-minute breaks, 30 minutes apart) for when you really need them.
- **Hard to get around:** once a block starts, it runs until it ends. Quitting the app, changing the clock or restarting doesn't stop it, and you can't loosen the schedule mid-block. You can still add sites.
- **Starts stopped:** set everything up first, then press **Start Moat**. Moat tells you exactly what will happen before anything is blocked.
- **Updates itself.**

Moat lives in the menu bar and needs macOS 15 or later (Apple silicon or Intel).

## Install

1. Download the latest `Moat-<version>.zip` from [Releases](https://github.com/drchrispinnock/moat-releases/releases/latest).
2. Unzip it, drag **Moat** into **Applications**, and open it.
   Moat isn't notarized by Apple, so the first time you open it, macOS may refuse. If so, go to **System Settings → Privacy & Security**, click **Open Anyway**, and confirm.
3. Moat asks for your password once, to install its blocking service.
4. Click the shield in the menu bar, choose **Settings…**, set up your lists and schedule, then press **Start Moat…**.

## How it blocks

A small background service, running as root, blocks sites through `/etc/hosts` and the macOS packet filter (`pf`), so it works in every browser, including ones that use DNS-over-HTTPS. It re-checks every few seconds, so editing those files by hand doesn't help either.

---

This repository holds Moat's releases and its update feed (`appcast.xml`).
