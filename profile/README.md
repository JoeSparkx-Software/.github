# JoeSparkx Software

**Independent software development for Linux and Windows.**

Practical, native applications, tools and utilities built with a focus on making awkward things easier. Projects range from Linux audio enhancement to gaming utilities, with an emphasis on usability and open-source community development.

[Website](https://joesparkx-software.github.io/) · [GitHub](https://github.com/JoeSparkx-Software) · [Ko-fi](https://ko-fi.com/joesparkx)

## Projects

### <img src="CFX-Audio-Logo.png" width="36" alt="" valign="middle"> CFX Audio

Free, open-source, native Linux audio enhancement powered by FxSound's DSP engine, with a purpose-built Rust/libcosmic interface and native PipeWire integration.

<p align="center">
  <a href="https://joesparkx-software.github.io/cfx-audio/">
    <img src="CFX.png" alt="CFX Audio showing live spectrum visualisation, audio effects and the 31-band equaliser" width="720">
  </a>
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

### Windows XIV Authenticator
<p align="center">
  <img
    src="https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator/blob/main/WindowsXIVAuthenticator/assets/JSSAuthenticatorpic.png?raw=true"
    alt="Windows XIV Authenticator"
    width="420"
  />
</p>
A lightweight native Windows authenticator built for use with XIVLauncher.

Features include:

- TOTP authentication code generation
- Direct OTP handoff to XIVLauncher
- Launch XIVLauncher and send a fresh OTP automatically
- QR code import from image files
- QR code import directly from the Windows clipboard
- Google Authenticator export support
- Secure local secret storage using Windows DPAPI
- Optional Windows Hello verification
- Built-in stable release update checking
- Installer and portable builds

[Source code](https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator) · [Downloads](https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator/releases)

---

### Windows XIV Authenticator XL Provider

[![Windows XIV Authenticator XL Provider](https://github.com/JoeSparkx-Software/.github/blob/main/profile/otpprovider.png)](https://github.com/JoeSparkx-Software/WindowsXIVAuthenticator-XLProvider)

A small OTP provider DLL for XIVLauncher that lets it fetch one-time passwords from [Windows XIV Authenticator](https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator).

I built my own authenticator integration as the first test case for the provider system and confirmed the full flow works end to end:

**XIVLauncher → Provider DLL → Windows XIV Authenticator → Windows Hello → OTP → Login**

The provider repo also includes a simple example implementation so anyone wanting to support another authenticator can fork it or copy the sample and wire in their own provider.

[Provider DLL](https://github.com/JoeSparkx-Software/WindowsXIVAuthenticator-XLProvider) · [Windows XIV Authenticator](https://github.com/JoeSparkx-Software/WindowsXIV-Authenticator/releases)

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

For Windows XIV Authenticator, no authenticator secrets, account credentials, telemetry, or usage data are sent to JoeSparkx Software.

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
