<div align="center">
  <a href="https://github.com/ClinicalSuppression/hermes-config-backup">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">Hermes Config Backup</h3>

  <p align="center">
    My automated backup and monitoring plugin for Hermes and Hermes Desktop.
    <br />
    <a href="https://github.com/ClinicalSuppression/hermes-config-backup"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/ClinicalSuppression/hermes-config-backup/issues">Report Bug</a>
    ·
    <a href="https://github.com/ClinicalSuppression/hermes-config-backup/issues">Request Feature</a>
  </p>
</div>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

This is my backup plugin for Hermes and Hermes Desktop. The plugin name is `config_backup` (version 0.2.1 in `plugin.yaml`). It compresses my core configuration files, memories, skills, and `.env` credentials into zip archives on a timer, keeps up to 30 archives, writes a `.sha256` checksum sidecar for each one, and warns me if a backup's size moves in a way it should not.

What it does:

- **Scheduled backups:** runs on a configurable timer, every 24 hours by default.
- **Manual trigger:** a "Backup Now" button in the Hermes Desktop UI panel.
- **SHA256 checksums:** every archive gets a `.sha256` sidecar file.
- **Integrity auditing:** on scheduled runs, it checks the retained backups against their sidecars and logs a warning if one does not match.
- **One-click restore:** "Restore Latest Backup" asks for explicit confirmation, verifies the checksum, makes a pre-restore safety snapshot first, then restores in the background. It keeps up to 5 safety snapshots by default.
- **Backup health status:** an action that reports archive count, disk usage, the latest backup timestamp, and checksum verification status.
- **Compression statistics and logging:** file count, uncompressed size, compressed size, and compression ratios go into the log.
- **Startup size anomaly detection:** on launch it compares the new backup against the average size of the last 3 archives. A shift of 20% or more triggers a desktop notification or TUI warning.
- **Smart pruning:** it keeps the latest 30 backups and their checksum sidecars.
- **Exclusions:** it skips heavy logs and the `cache`, `logs`, `sandboxes`, `tmp`, and `node_modules` folders, plus active sandboxes.

### Built With

* [![Python][Python-shield]][Python-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

* Hermes or Hermes Desktop, with a plugins directory.

### Installation

1. Clone or copy this plugin folder into my Hermes plugins directory:
   - Linux/macOS: `~/.hermes/plugins/config_backup/`
   - Windows: `%LOCALAPPDATA%\hermes\plugins\config_backup\`
2. Restart Hermes Desktop or the Hermes gateway.

### Configuration

I set the plugin options in my global `~/.hermes/config.yaml`:

```yaml
plugins:
  config_backup:
    backup_enabled: true
    backup_interval_hours: 24
    backup_destination: "~/hermes_backups"
    max_backups_to_keep: 30
    max_restore_snapshots_to_keep: 5
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

I use the three actions in the Hermes Desktop UI panel:

- **Backup Now:** creates a new timestamped archive and checksum sidecar.
- **Restore Latest Backup:** asks for explicit confirmation, verifies the archive checksum, creates a pre-restore safety snapshot, then restores in the background. Old safety snapshots are pruned to `max_restore_snapshots_to_keep` (default 5).
- **Backup Health Status:** returns backup count, total disk usage, the latest backup timestamp, and checksum verification status.

To run my test suite:

```powershell
pytest
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

I have not published a roadmap for this project. See the open issues for anything proposed.

See the [open issues](https://github.com/ClinicalSuppression/hermes-config-backup/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See `License` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Chris Miller - chrispm84@gmail.com

Project Link: [https://github.com/ClinicalSuppression/hermes-config-backup](https://github.com/ClinicalSuppression/hermes-config-backup)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[contributors-shield]: https://img.shields.io/github/contributors/ClinicalSuppression/hermes-config-backup.svg?style=for-the-badge
[contributors-url]: https://github.com/ClinicalSuppression/hermes-config-backup/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ClinicalSuppression/hermes-config-backup.svg?style=for-the-badge
[forks-url]: https://github.com/ClinicalSuppression/hermes-config-backup/network/members
[stars-shield]: https://img.shields.io/github/stars/ClinicalSuppression/hermes-config-backup.svg?style=for-the-badge
[stars-url]: https://github.com/ClinicalSuppression/hermes-config-backup/stargazers
[issues-shield]: https://img.shields.io/github/issues/ClinicalSuppression/hermes-config-backup.svg?style=for-the-badge
[issues-url]: https://github.com/ClinicalSuppression/hermes-config-backup/issues
[license-shield]: https://img.shields.io/github/license/ClinicalSuppression/hermes-config-backup.svg?style=for-the-badge
[license-url]: https://github.com/ClinicalSuppression/hermes-config-backup/blob/main/License
[Python-shield]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
