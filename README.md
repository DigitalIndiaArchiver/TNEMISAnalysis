# TNEMISAnalysis — TN-EMIS-CELL Android apps tracker

A public snapshot of Google Play metadata for the Android apps published by Tamil Nadu's School Education Department (TN-EMIS-CELL / TNSED).

Maintained by [DigitalIndiaArchiver](https://github.com/DigitalIndiaArchiver).  
**Data:** https://flatgithub.com/DigitalIndiaArchiver/TNEMISAnalysis

## What is tracked

`APPS.md` is the human-readable index of **9 apps**, including TNSED Manarkeni, TNSED Attendance, TNSED Schools, TNSED Parents, Illam Thedi Kalvi, TNSED Administrators, TNSED Admins and TNSED ACiS. For each app it records package name, version, max installs, Play Store score, rating counts and links to the raw metadata files.

`data/` contains JSON snapshots per package, by metadata type:

| File prefix | Contents |
|---|---|
| `AppInfo_<package>.json` | app title, developer, version, installs, rating, description and listing metadata |
| `Permissions_<package>.json` | declared Android permissions |
| `DataSafety_<package>.json` | Google Play data-safety disclosures |
| `Reviews_<package>.json` | Play Store reviews snapshot |
| `Criterias_<package>.json` | app-content/rating criteria fields |
| `DevInfo_TN-EMIS-CELL.json` | developer account listing |

Example packages: `in.gov.tnschools.tnemis`, `in.gov.tnschools.parent`, `in.gov.tnschools.itk`, `in.gov.tnsedattendance.tnemis`, `in.gov.tnsedstudent.tnemis`, `com.tnsed_administrators`, `com.tnscdacis`, `in.gov.tnschools.monitoring`, `in.gov.tnschools.tamilpta`.

## Usage

Browse `APPS.md` for the summary table, or query the raw JSON directly from GitHub/flatgithub:

```sh
# Permissions recorded for TNSED Schools
curl -s https://raw.githubusercontent.com/DigitalIndiaArchiver/TNEMISAnalysis/main/data/Permissions_in.gov.tnschools.tnemis.json | jq .

# Find app info for TNSED Parents
curl -s https://raw.githubusercontent.com/DigitalIndiaArchiver/TNEMISAnalysis/main/data/AppInfo_in.gov.tnschools.parent.json | jq '.title, .version'
```

These are point-in-time snapshots for public-interest scrutiny of the state's education-data apps; they are not live Play Store data.

## Repository layout

```
APPS.md       summary table of all tracked apps
data/         per-package JSON snapshots by metadata type
LICENSE       MIT
```

## Related

- DigitalIndiaArchiver: https://github.com/DigitalIndiaArchiver
- CashlessConsumer: https://cashlessconsumer.in
