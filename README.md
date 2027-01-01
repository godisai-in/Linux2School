# Linux2School: FOSS for Schools

Slides for introducing Linux and free and open source software (FOSS) to government schools, starting in Coimbatore. This is a volunteer effort of the [Tamil Linux Community](https://forums.tamillinuxcommunity.org/).

## Why we are doing this

Many government school students have not had the chance to explore what a computer can do. This initiative began with a [call for volunteers](https://forums.tamillinuxcommunity.org/t/call-for-volunteers-bring-linux-and-open-source-to-government-schools-in-coimbatore/3540) on 14 October 2026, following a discussion at a KanchiLUG meeting.

We want to:

- install Linux on school computers, starting with **one computer in one school**
- show teachers and students how to do their syllabus exercises on it
- help teachers feel confident using and maintaining it after we leave
- extend to more computers only if students and teachers want it

"Free" here means freedom: to use, study, change and share the software. It does not only mean zero cost.

### The plan

| Phase | What happens |
|---|---|
| 1. Prepare | Choose one school, write a one-page letter, and list which lab exercises work on Linux |
| 2. Approach | Ask for permission for one computer: dual boot or a separate machine |
| 3. Install and support | Install Linux, and leave a short guide and a help contact |
| 4. Grow | Meet interested students, review, and extend if there is demand |

**Status:** on 26 October 2026, a volunteer reported permission from the Government Higher Secondary School, Saranampatti, Coimbatore. Still to be decided, according to the thread: the operating system, the plan for students, and an official Linux2School page on the Kaniyam website in English and Tamil.

### How to help

Volunteers are needed to install systems, teach, support teachers, translate into Tamil, and coordinate with schools. You do not need to be an expert. Reply in the [forum thread](https://forums.tamillinuxcommunity.org/t/call-for-volunteers-bring-linux-and-open-source-to-government-schools-in-coimbatore/3540).

## Files

| File | What it is |
|---|---|
| [foss-for-schools.odp](foss-for-schools.odp) | The merged deck: 31 slides, with speaker notes. Edit this one. |
| [foss-for-schools.pdf](foss-for-schools.pdf) | The same slides with fonts embedded. Safest for presenting on another computer. |
| [foss-for-schools-tam.odp](foss-for-schools-tam.odp) | The tamil translated version of the `foss-for-schools.odp` file. |
| [foss-for-schools-tam.pdf](foss-for-schools-tam.pdf) | The same tamil translated slides in PDF format. Safest for presenting in tamil on another computer. |
| [foss-for-schools-script.md](foss-for-schools-script.md) | Heading, text, visual and speaker notes for every slide |
| [images/](images/) | The ten drawings used in the deck, as editable SVG and as PNG |
| [Free Software.odp](https://gitlab.com/Meenkulambu/linux2school/-/blob/main/Free%20Software.odp) (on GitLab) | Source deck 1, on software freedom. Not stored here until the cartoon licence is confirmed. |
| [why-linux-facts.odp](why-linux-facts.odp) | Source deck 2, on Linux facts and sources |

The merged deck is in English and also have tamil translated version, for teachers and headmasters. Its goal is that each school tries one FOSS tool within the month. Slides 4, 8, 12, 23 and 30 have audience questions. Slides 15, 19 and 27 are live demos: rehearse them first.

## Fonts

All fonts use the [SIL Open Font License 1.1](https://openfontlicense.org/), which allows free use, sharing and embedding.

| Font | Used for | Copyright |
|---|---|---|
| [Baloo Thambi 2](https://fonts.google.com/specimen/Baloo+Thambi+2) Bold | Headings | The Baloo 2 Project Authors |
| [Mukta Malar](https://fonts.google.com/specimen/Mukta+Malar) Regular, SemiBold | Body text, emphasis | Ek Type |
| [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) Regular | Commands and code | The JetBrains Mono Project Authors |

Install the fonts before opening the `.odp`, then restart LibreOffice. On Linux, copy the font files to `~/.local/share/fonts/` and run:

```bash
fc-cache -f
```

If headings do not look bold, install the static `BalooThambi2-Bold.ttf`. LibreOffice 7.3 did not show Bold from the variable font file, `BalooThambi2[wght].ttf`.

## Software in the slides

| Software | School use in the slides | Licence |
|---|---|---|
| [LibreOffice](https://www.libreoffice.org/about-us/licenses/) | Class 8 mathematics: averages and charts | Mozilla Public License 2.0 |
| [Stellarium](https://stellarium.org/) | Class 6 science: follow the Moon | [GPL 2](https://github.com/Stellarium/stellarium) |
| [Kig](https://apps.kde.org/kig/) | Class 9 mathematics: angles of a triangle | GPL 2 or later |
| [Python](https://docs.python.org/3/license.html) | Class 12 computing: a short program | PSF License 2 |
| [Audacity](https://www.audacityteam.org/) | Class 7 Tamil: record a poem | [GPL 3](https://github.com/audacity/audacity/blob/master/LICENSE.txt) |
| [GIMP](https://www.gimp.org/about/) | Class 9 art: design a poster | GNU GPL |
| [GCompris](https://www.gcompris.net/index-en.html) | Classes 1 to 4: counting games | GNU AGPL |
| [VLC](https://www.videolan.org/vlc/) | Playing video and audio lessons | Free and open source, as the project states |

Linux Mint and BOSS Linux also appear, as examples of Linux systems. Each contains many programs under different licences.

The class and subject pairings are suggestions. Check them against your syllabus.

**About GeoGebra:** it is free for non-commercial use, but commercial use needs a [separate agreement](https://www.geogebra.org/license). It therefore does not meet the [Open Source Definition](https://opensource.org/osd). The slides use it only as an example of why to check a licence.

## Sources for the facts

Slide numbers refer to `foss-for-schools.odp` and `foss-for-schools-tam.odp`. Sources were checked in December 2026.

| Slide | Topic | Source |
|---|---|---|
| 5, 6, 8 to 12 | Meaning of free software; four freedoms | [GNU Project](https://www.gnu.org/philosophy/free-sw.html) |
| 13 | Android uses a Linux-based kernel | [Android documentation](https://source.android.com/docs/core/architecture/kernel) |
| 13 | Linux on TOP500 supercomputers | [Wikipedia: TOP500](https://en.wikipedia.org/wiki/TOP500) |
| 4, 13, 24 | Hi-Tech labs in Tamil Nadu | [Asha Chennai, April 2025](https://chennai.ashanet.org/news/2025/08/infrastructure-assessment-report-april-2025-2/) |
| 14 | Windows 11 requirements | [Microsoft Learn](https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements) |
| 14, 15 | Linux Mint requirements | [Linux Mint FAQ](https://linuxmint.com/faq.php) |
| 16 | Windows 10 support dates | [Microsoft Support](https://support.microsoft.com/en-us/windows/windows-10-support-has-ended-on-october-14-2025-2ca8b313-1946-43d3-b55c-2b95b107f281) |
| 19 | Python turtle | [Python documentation](https://docs.python.org/3/library/turtle.html) |
| 7, 21 | Open source definition; GeoGebra terms | [GeoGebra](https://www.geogebra.org/license), [OSI](https://opensource.org/osd) |
| 22 | Kerala schools | [The News Minute, 15 May 2019](https://www.thenewsminute.com/kerala/how-switching-linux-based-free-os-saving-kerala-govt-schools-rs-3000-crore-101844) |
| 25 | Bala Swecha test scores | [MVGR College project page](https://ubadev.dhanushinfotech.com/view-success-story-details/maharaj-vijayaram-gajapathi-raj-college-of-engineering-bala-swecha-virtual-lab-operating-system) |
| 28 | Trial plan and school permission | [Forum thread](https://forums.tamillinuxcommunity.org/t/call-for-volunteers-bring-linux-and-open-source-to-government-schools-in-coimbatore/3540) |
| 29 | Dr A.P.J. Abdul Kalam's words | [Speech text, NCAR 2010 (PDF)](https://ncar2010.fsmi.in/sites/default/files/speech_by%20_abdulkalam.pdf) |

Two figures need care when quoted:

- **Kerala's ₹3,000 crore saving** is an estimate by KITE, the state's school technology agency. It is not an audited figure.
- **The rise from 35% to 84%** is one college project's report on its own work. It is not a result for all of Andhra Pradesh.

## Images

The merged deck uses the Tamil Linux Community logo, which belongs to the community, and ten drawings made for this project. The drawings explain some of the same ideas as the cartoons in source deck 1, but they are new artwork and copy none of it.

| Drawing | Slide | Shows |
|---|---|---|
| [01](images/01-who-gives-the-instructions.svg) | 2 | A person gives a computer its steps |
| [02](images/02-a-program-is-a-list-of-steps.svg) | 3 | A program is a list of steps |
| [03](images/03-users-control-the-program.svg) | 6 | Users control the program |
| [04](images/04-the-program-controls-the-users.svg) | 6 | The program controls the users |
| [05](images/05-freedom-use.svg) | 9 | Freedom to use |
| [06](images/06-freedom-study.svg) | 10 | Freedom to study |
| [07](images/07-freedom-share.svg) | 11 | Freedom to share |
| [08](images/08-freedom-improve.svg) | 12 | Freedom to improve and share changes |
| [09](images/09-open-and-closed-software.svg) | 7 | Open and closed software |
| [10](images/10-sharing-builds-a-community.svg) | 29 | Sharing builds a community |

To change a drawing, open its SVG file in [Inkscape](https://inkscape.org/), which is free software. Install the fonts listed above first, because the text stays editable. The drawings were saved with Inkscape 1.4.4.

The source decks contain images that were **not** carried over, because their licences are missing or unconfirmed:

- **Cartoons:** the [forum thread](https://forums.tamillinuxcommunity.org/t/call-for-volunteers-bring-linux-and-open-source-to-government-schools-in-coimbatore/3540/22) says they come from Richard Stallman's TEDx talk. Confirm the licence and add credit before sharing that deck. The talk's recording is reported to be under a no-derivatives licence, which would not allow edited versions.
- **News screenshots and the photo of Dr Kalam:** no licence or credit is given.

## Related repositories

- [govt-schools-linux-initiative](https://github.com/syedjaferk/govt-schools-linux-initiative) on GitHub, shared in the thread for "Why Linux?"
- [linux2school](https://gitlab.com/Meenkulambu/linux2school) on GitLab, shared in the thread for "Free Software"

## Licence

The merged deck, its script, the drawings in `images/` and this README are licensed under the [GNU Affero General Public License, version 3](https://www.gnu.org/licenses/agpl-3.0.html) (AGPL 3). The full text is in [LICENSE](LICENSE). You may use, change and share them. If you share a changed version, keep the same licence.

This licence does not cover the fonts, the software named above, the community logo, or third-party images in the two source decks. Those keep their own terms.
