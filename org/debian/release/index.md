Release standards (RC bugs)
----------

[What they are for packages](https://release.debian.org/testing/rc_policy.txt)
[What they are for architectures](https://release.debian.org/testing/arch_policy.html)
[Which of them aren't being met](https://bugs.debian.org/release-critical)
[Architecture status](https://release.debian.org/testing/arch_qualify.html)
[Freeze policy](https://release.debian.org/testing/freeze_policy.html)
[Unblock requests FAQ](https://release.debian.org/testing/FAQ.html)

Recent stable release updates
----------

* `[2026-05-26]` [Bits from the SRMs](https://lists.debian.org/debian-devel-announce/2026/05/msg00004.html)
* `[2025-08-09]` [Bits from the Stable Release Managers](https://lists.debian.org/aJe0GaBk6XYuZugI@powdarrmonkey.net)
* `[2019-08-04]` [Bits from the Stable Release Managers](https://lists.debian.org/1564950897.14830.21.camel@adam-barratt.org.uk)

Recent release updates
----------

* `[2026-12-15]` [Bits from the Release Team: forky freeze planning](https://lists.debian.org/debian-devel-announce/2026/12/msg00005.html)
* `[2026-05-10]` [Bits from the Release Team](https://lists.debian.org/debian-devel-announce/2026/05/msg00001.html)
* `[2025-08-09]` [Bits from the Release Team: checks, calendars, and cleanups](https://lists.debian.org/debian-devel-announce/2025/09/msg00001.html)
* `[2025-08-09]` [Bits from the Stable Release Managers](https://lists.debian.org/debian-devel-announce/2025/08/msg00003.html)
* `[2025-08-09]` [Bits from the Release Team: Let's Fork(y)!](https://lists.debian.org/debian-devel-announce/2025/08/msg00002.html)
* `[2025-07-19]` [trixie release planning](https://lists.debian.org/debian-devel-announce/2025/07/msg00003.html)
* `[2025-05-18]` [Bits from the Release Team: hard frozen trixie](https://lists.debian.org/debian-devel-announce/2025/05/msg00004.html)
* `[2025-03-29]` [Bits from the Release Team: trixie freeze started](https://lists.debian.org/debian-devel-announce/2025/03/msg00011.html)
* `[2025-01-22]` [Bits from the Release Team: trixie freeze dates](https://lists.debian.org/debian-devel-announce/2025/01/msg00004.html)
* `[2023-12-16]` [Bits from the Release Team: Cambridge sprint update](https://lists.debian.org/debian-devel-announce/2023/12/msg00003.html)

Planned point releases
----------

Planned point releases to Q2 2027 are as follows:

|               Date               |Versions|Notes|
|----------------------------------|--------|-----|
|**16 Jan 2027** (changed from 9th)|  13.9  |     |
|           13 Mar 2027            | 13.10  |     |
|            8 May 2027            | 13.11  |     |

These dates are subject to change and the confirmed date for each version will be announced via [debian-stable-announce@lists.debian.org](https://lists.debian.org/debian-stable-announce).

Key release dates
----------

* `2027-03-15` [Transition and Toolchain Freeze](https://release.debian.org/testing/freeze_policy.html#transition)
* `2027-04-15` [Soft Freeze](https://release.debian.org/testing/freeze_policy.html#soft)
* `2027-05-15` [Hard Freeze - for key packages and packages without autopkgtests](https://release.debian.org/testing/freeze_policy.html#hard)
* `[TBA]` [Full Freeze](https://release.debian.org/testing/freeze_policy.html#full)
* `[TBA]` Deadline for unblock requests

Useful links
----------

* [Frozen packages](https://release.debian.org/britney/hints/freeze)
* [Removal and entering hints](https://release.debian.org/britney/hints/)
* [On the topic of key packages and autoremoval](https://release.debian.org/key-packages.html)
* [List of candidates for automatic removal from testing](https://udd.debian.org/cgi-bin/autoremovals.cgi)
* [List of key packages](https://udd.debian.org/cgi-bin/key_packages.yaml.cgi)
* [Requirements for reproduce builders](https://release.debian.org/reproducible-builds-host-requirements.html)
* [Packages blocked from uploads to unstable due to transitions](https://ftp-master.debian.org/transitions.yaml)
* [Transition tracker](https://release.debian.org/transitions/)
* [Documentation on requesting binNMUs and other wanna-build actions](https://release.debian.org/wanna-build.html)
* [NEW queue summary for stable-proposed-updates](https://release.debian.org/proposed-updates/stable.html)
* [Autopkgtest pseudo excuses for experimental](https://release.debian.org/britney/pseudo-excuses-experimental.html)
* [Our wiki site](https://wiki.debian.org/Teams/ReleaseTeam)
* [Our tools](https://release.debian.org/tools.html)

Suite update policy
----------

[stable](https://www.debian.org/releases/stable/)Fast response for security updates. Minor updates include
security and other important fixes only. Major updates are sourced
from testing, and are infrequent, but large. [testing](https://www.debian.org/devel/testing)Security updates are irregular and unreliable. Release standards
are almost continually met. Updates are automatically sourced from
unstable, happen four times each day and are usually small. [unstable](https://www.debian.org/releases/sid/)Security updates are made by the maintainer; they may not be
effective on all architectures, and may be delayed. Packages uploaded
may not meet release standards, but any breakage is expected to be fixed
promptly. Updates are made by maintainers. experimentalPackages that are not suitable for widespread use yet. They may
or may not meet release standards, as it is commonly used as a staging area
for uploads to unstable. Updates are made by maintainers.
