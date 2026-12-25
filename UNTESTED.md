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
