# UNTESTED

- 2026-10-08 (a114): q4os-chrome 4.12-a2 - the Chrome version check reads/writes its stamp through q4os-base's
  kreadcfgpm/kwrtcfgpm (Trinity-free Plasma). Fixed in source only: NOT built, NOT published (the site serves 4.12-a1).
- 2026-12-23 (a219): 4.12-a2 prerm runs the clean-up script from a root-only directory instead of
  `/tmp/post_gchr_remove.sh`. Built; tested on an amd64 trixie Trinity VM: 4.12-a2 installed over 4.12-a1, then
  Chrome removed with apt (repository removed, default browser back to Chromium). Not tested: removal through
  the Software Centre, Plasma, other editions. The .qsi on the site still carries 4.12-a1.

## 4.12-a2 (a226, 2026-12-25, TODO 247)

- Corrected unattended-upgrades origin of the Q4OS Chrome repository: tested on trixie only, with unattended-upgrades'
  own matcher. Not tested on the other editions.

- 2026-12-25 (a229, a225 F110, F111; 4.12-a2): the automatic-update rule keeps both origins ("o=chrome.qexarepo.q4os.org" and
  "o=q4os.org"); the low-memory warning comes below 1800 MB with a plain text. Checked on Q4OS 6: unattended-upgrades reads the
  rule file and lists both origins; the warning window was shown by hand (the kdialog line); a 2 GB VM reports 1973 MB. The deb
  builds. Not tested: Q4OS 5 (the edition the second origin is for), an installer run.

## 4.12-a2 published 2026-12-26 (a232)

- Tested before publishing (report: a_my_files/task_records/a232_extras_publish): upgrade from 4.12-a1 on Q4OS 6 and Quark 26.04, from 4.10-a1 on Q4OS 5 and
  Quark 24.04 (clean; Chrome starts; the repository's origin is allowed for unattended-upgrades on all four); removal through the Software Centre on Q4OS 6
  Plasma; the installer file 4.12-a2 on Q4OS 6 (low-memory window at 1469 MB) and on Quark 26.04; the version check through kreadcfgpm/kwrtcfgpm in a Q4OS 6
  Trinity session. This closes the open points above.
- OPEN, TODO [285] (old, also in 4.12-a1 and 4.10-a1): postrm deletes the conffile `/etc/apt/apt.conf.d/52unattended-upgrades-chrome` on removal; dpkg does not put it
  back at a reinstall, so after "remove, install again" Chrome has no automatic-update rule. Fix: drop that `rm` from postrm.
- Not tested: Q4OS 7 beyond a clean upgrade (testing tier).

## 4.12-a3: removing the package keeps its automatic-update rule (TODO 285)
Tested 2026-12-26 on Q4OS 6 (VM, upgrade from the published 4.12-a2, built deb): after "apt remove" the file
/etc/apt/apt.conf.d/52unattended-upgrades-chrome stays (package state rc), after the next install it is there and
apt-config shows the Google rule; a purge removes it and a new install brings it back. Not tested: Q4OS 5, Q4OS 7,
a run of unattended-upgrades itself. Not healed: a PC where an older version already deleted the file (removed and
installed again before 4.12-a3) - dpkg keeps it deleted; "apt purge q4os-chrome" and a new install bring it back.
The installer file (.qsi) is not rebuilt.
