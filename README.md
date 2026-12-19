# Kollefranz's Scoop Bucket

[![Tests](https://github.com/Kollefranz/scoop-repo/actions/workflows/ci.yml/badge.svg)](https://github.com/Kollefranz/scoop-repo/actions/workflows/ci.yml) [![Excavator](https://github.com/Kollefranz/scoop-repo/actions/workflows/autoupdate.yml/badge.svg)](https://github.com/Kollefranz/scoop-repo/actions/workflows/autoupdate.yml)

A custom [Scoop](https://scoop.sh) bucket containing useful tools and applications.

## Getting Started

To add this bucket to your Scoop configuration, run the following command:

```powershell
scoop bucket add kollefranz https://github.com/Kollefranz/scoop-repo
```

Then install an app:

```powershell
scoop install kollefranz/passenger-ide
```

## Apps

| Name | Description |
| --- | --- |
| `Exiled-Exchange-2` | [Price-checking overlay for Path of Exile 2](https://github.com/Kvan7/Exiled-Exchange-2) |
| `passenger-ide` | [Free, open source C# and .NET IDE](https://passenger-ide.net/) |

Versions are checked every 4 hours by the Excavator workflow. A new release is only picked up once it has been public for 7 days, so a broken or malicious upstream release has time to be noticed and pulled before it reaches you; each app's `checkver` script holds that rule. Hashes are fixed in the manifests, so a release file swapped out after the fact fails to install.
