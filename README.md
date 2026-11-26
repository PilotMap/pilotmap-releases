# PilotMap releases

Signed software packages for PilotMap aviation weather maps (https://pilotmap.co).

Maps check this repository every hour and install new releases by themselves. Each release has two
assets: `pilotmap-<version>.tar.gz` (the map software) and `pilotmap-<version>.tar.gz.sig` (its
ECDSA P-256 signature). A map installs a package only if the signature verifies with a PilotMap key
it already carries, and only if the package was built for this repository.

This repository holds release packages only. There is no source code here, and issues are not
monitored: for help, see https://pilotmap.co.
