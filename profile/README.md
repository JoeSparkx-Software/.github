# JoeSparkx Software

**Independent software development for Linux and Windows.**

Practical, native applications, tools and utilities built with a focus on making awkward things easier. Projects range from Linux audio enhancement to gaming utilities, with an emphasis on usability and open-source community development.

[Website](https://joesparkx-software.github.io/) · [GitHub](https://github.com/JoeSparkx-Software) · [Ko-fi](https://ko-fi.com/joesparkx)

## Projects

### <img src="CFX-Audio-Logo.png" width="36" alt="" valign="middle"> CFX Audio

Free, open-source, native Linux audio enhancement powered by FxSound's DSP engine, with a purpose-built Rust/libcosmic interface and native PipeWire integration.

<p align="center">
  <a href="https://joesparkx-software.github.io/cfx-audio/"><img src="https://raw.githubusercontent.com/JoeSparkx-Software/joesparkx-software.github.io/main/cfx-audio/assets/cfx-banner.png" alt="CFX Audio — system-wide audio enhancement for Linux, featuring Nancy the cat" width="720"></a>
</p>

- System-wide audio enhancement for music, games, browsers and other applications
- Clarity, ambience, surround sound, dynamic boost and bass enhancement
- Up to 31-band equalisation and customisable presets
- Real-time spectrum visualisation
- Signed DEB and RPM packages for x86-64 Linux

**Public alpha testing** — designed with the COSMIC desktop in mind, with wider Linux compatibility. Feedback, bug reports and contributions are welcome.

Licensed under AGPL-3.0-or-later.

[Website](https://joesparkx-software.github.io/cfx-audio/) · [Source code](https://github.com/JoeSparkx-Software/CFX-Audio) · [Downloads](https://github.com/JoeSparkx-Software/CFX-Audio/releases) · [SourceForge](https://sourceforge.net/projects/cfx-audio/)

---

### Linux XIV Authenticator

<p align="center">
  <a href="https://joesparkx-software.github.io/linux-xiv-authenticator/"><img src="https://raw.githubusercontent.com/JoeSparkx-Software/joesparkx-software.github.io/main/linux-xiv-authenticator/assets/lxivauthenticator.png" alt="Linux XIV Authenticator — secure desktop OTP for Linux" width="720"></a>
</p>

Free, open-source desktop authenticator for Final Fantasy XIV, built in Rust with Iced.

- Local six-digit TOTP generation and live countdown
- Encrypted vault with passphrase or optional TPM 2.0 protection
- QR image and compatible Google Authenticator export import
- Direct OTP handoff to XIVLauncher and launch-and-send workflow
- Native X11 and Wayland support; DEB and RPM packages

Licensed under AGPL-3.0-or-later.

[Website](https://joesparkx-software.github.io/linux-xiv-authenticator/) · [Install with APT](https://joesparkx-software.github.io/LinuxXIV-Authenticator-APT/) · [Source code](https://github.com/JoeSparkx-Software/LinuxXIV-Authenticator) · [Downloads](https://github.com/JoeSparkx-Software/LinuxXIV-Authenticator/releases)

---

### Windows XIV Authenticator

<p align="center">
  <a href="https://joesparkx-software.github.io/windows-xiv-authenticator/"><img src="https://raw.githubusercontent.com/JoeSparkx-Software/joesparkx-software.github.io/main/windows-xiv-authenticator/assets/windows-xiv-banner.png" alt="Windows XIV Authenticator — secure desktop OTP for Windows" width="720"></a>
</p>

A free, native Windows desktop authenticator for Final Fantasy XIV and XIVLauncher.

- Local six-digit TOTP generation and QR import, including compatible Google Authenticator exports
- Direct OTP handoff and launch-and-send workflow for XIVLauncher
- Version 2: TPM-backed encrypted vault, Windows Hello unlock and local CLI
- Windows 11 x64 with TPM 2.0 and Windows Hello; legacy 1.0.x releases use DPAPI for compatibility

Free to use and source available (see the project's licence).

[Website](https://joesparkx-software.github.io/windows-xiv-authenticator/) · [Source code](https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator) · [Downloads](https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator/releases)

---

## Development

JoeSparkx Software develops native applications across two desktop platforms.

| Linux | Windows |
| --- | --- |
| Rust, C and C++ | C# and .NET |
| libcosmic and Wayland/X11 | WPF |
| PipeWire audio integration | Windows desktop and platform APIs |
| Cargo, CMake and systemd | .NET desktop tooling |
| DEB and RPM packaging | Installer and portable builds |

Projects use GitHub for source control, collaboration, and where appropriate, automated builds and testing. Open-source projects welcome contributions within the terms of their respective licences.

---

## Support

JoeSparkx Software projects are developed independently and made available free to use.

If you find them useful and want to support further development, you can do so through [Ko-fi](https://ko-fi.com/joesparkx). Support is entirely optional and does not unlock features or functionality.

---

## Security

Security issues should be reported through the relevant project's GitHub repository where possible.

Both XIV authenticators generate codes locally and keep their vaults on the user's device. Keep an independent authenticator as a backup.

---

## Community

- [JoeSparkx Software website](https://joesparkx-software.github.io/)
- [GitHub organisation](https://github.com/JoeSparkx-Software)
- [Discord](https://discord.gg/WCevxNTjCa)
- [Ko-fi](https://ko-fi.com/joesparkx)

---

## Disclaimer

JoeSparkx Software develops independent community projects and is not affiliated with or endorsed by Square Enix, FINAL FANTASY XIV, XIVLauncher, System76 or the FxSound project.

CFX Audio makes use of FxSound's open-source DSP engine, with thanks to its developers and contributors. References to COSMIC describe desktop compatibility, not an official association.

Individual projects may include additional project-specific disclaimers, licences and attribution requirements.
