# Awig OS v0.91, the proof of concept stick: the math constitution on a live stick (work in progress)

**Read this before you start a computer from it.**

This is a proof of concept, and it is work in progress. It is not a full build of Awig OS and it is not an operating system you can use. The author named this release v0.91, for the code and this stick together; the number does not measure how complete the system is.

It is one USB image. The stick published in October started, printed its checks and halted; this one stays up until you type `end`. Our own C part starts a computer and runs one program, a shell (a small Linux worker in a box carries the USB keys).

The new mathematical constitution decides each act that you type there that proposes a change or reads a view (the words `law`, `record` and `hash` read directly and are put to no gate), and each act of the rows that the shell's programs write (the clock writes none). The answer names the rule that allows the act, or gives the reason for a no.

The C part's work and the rows it stores are all in memory. The stick has no installer. By its build, its C part writes no disk sector, and no one measured what the stick does to a computer's own disks before and after a start (see the next paragraph). The rows of your sitting live in memory and are gone at power-off.

**Start it only on a computer you can afford to lose.** No one measured what this stick does to a computer's own disks before and after a start. In the lab the stick's image had the same sha256 before and after its start in a virtual machine; that is all that was measured. Treat your computer as one that you can afford to lose.

**What the stick touches on your computer.** By its build, as read in the code at the image's commit, the C part of Awig OS, the part that starts the computer, reads and writes no disk sector (it does read the registers of the computer's controllers), and the Linux worker loads five driver modules, none a disk driver; its stock kernel has disk drivers built in, and the box shows it one USB controller and no disk controller. The rows live in memory and end when the shell ends; the memory is gone at power-off. By a search of the C part's code, no call writes a firmware variable or the boot order. By the code, the worker never sets the computer's clock: it may read the clock chip and choose which register to read, and a write of a value to the chip is dropped, so that it reaches neither the time, nor the alarm, nor the battery-backed memory. No start read the clock before and after. The C part's only network driver is for a virtual machine's card; the computer's own network parts are not driven. It reads the computer's own tables and its devices' settings, and it changes the interrupt settings of the USB controller and puts them back when the worker ends. The worker also drives that controller through its own registers, and the C part reads the computer's clock. The kernel gives the box the one real USB controller, and nothing in this code limits that controller's own memory access. The loader and the computer's own firmware are other people's programs.

**Where it has run.** In the project's lab: the stick was started in a virtual machine on 16 December 2026; the lab's account stands below the test, in section 5. On a real computer: On 19 December 2026 the author started this image on an HP laptop (the author's word) and filmed the start (https://www.youtube.com/watch?v=gUi4kV18XWs); there the first key came from the laptop's own keyboard. Two earlier sticks, not published, were started on an HP laptop at the author's hands and filmed, on 24 November 2026 and on 13 December 2026. On the same evening the author started it on a desktop of his own (its start screen names GIGABYTE): the shell printed "started in 7.4 s" (its own count of its own start), 26 lines were typed and answered, and the last line was BODY-HALT; one line of its start read FAIL: DIRECTMAP, which a computer with more than 1 GB of memory prints (the author's film). On a Mac: on 19 December 2026 the author started this image on an old MacBook of his own; the C part started and the shell printed its opening lines, but no key could reach it: that Mac has no keyboard controller of the old kind, and its firmware had not turned the processor's virtualization on, so the box did not start (the screen's line: `BOX: none (feature control does not enable VMX outside SMX)`). The author's films of these two starts: the desktop, https://www.youtube.com/watch?v=ldcnGUN4rEk; the MacBook, https://www.youtube.com/watch?v=oxkXh0G2-lU. Whether it starts yours, and whether your keyboard is read, is what this image exists to find out. Pass or fail, please file it: [open a report](https://github.com/kfkchau/AWIG-OS/issues/new?template=poc-stick-report.md).

## How this stick differs from the October stick

| | Test stick 1, 3 October 2026 ([`test-stick/`](https://github.com/kfkchau/AWIG-OS/tree/main/test-stick)) | This stick ([this release](https://github.com/kfkchau/awig-os-sticks/releases/tag/v0.91)) |
|---|---|---|
| What the stick does | It "booted from a USB stick, printed its own checks, and halted" | It starts a shell and stays up |
| What a person can do | Nothing: it halted at its checks | Type acts and the words `law`, `may`, `why`, `view`, `record`, `hash` and `about`; create an operation and ask whether an act on it would pass; end a grant and put it back; run the listed programs |
| Who decides an act | No act of a person exists on that stick | The new mathematical constitution: 483 rules in force, and each answer names the rule or the reason |
| The record | A pinned record segment, carried as an input | The law of the stick's own commit as rows; each written act is stored in memory and read back equal (by the project's own account) |
| Programs | None | 40 listed; all but the clock write their acts as rows, and each act of their rows is decided by the one decider and then written (the screen's own sentence) |
| The computer's disks | "This image may write to a disk it finds" | By its build, the C part of this stick holds no driver for a disk of the computer. Its record disk is an image in memory. The Linux worker loads five driver modules, none a disk driver; its stock kernel has disk drivers built in, and the box shows it one USB controller and no disk controller. No one measured what the stick does to a computer's own disks before and after a start. |
| Shown on | One HP laptop, 3 October | This cut has been started in the lab, and on 19 December 2026 the author started it on an HP laptop (the author's word) and filmed the start; the screen's line KBD-FIRST names the computer's own keyboard controller as the source of the first key. |
| The image | 103,809,024 bytes | 173,015,040 bytes |
| Its source | "not in this tree yet" ... "the author provides it on request now" | The render of its commit (with the release tools of a later commit) is in the code repository at the tag `v0.91`, and as an archive among this release's files |

The plain kernel of September 2026, for a virtual machine, is on [the v0.7 release](https://github.com/kfkchau/AWIG-OS/releases/tag/c7-close).

## What this stick is not

- No account, no installer, no graphic front. The C part runs one program, the shell (the worker in its box carries the USB keys), and the shell runs the listed programs by typed lines. You act as the owner.
- The rows live in memory and end when the shell ends; the memory is gone at power-off. Nothing is kept on the stick (in the lab the stick's image had the same sha256 before and after its start in a virtual machine; the laptop's stick was not re-hashed).
- The new constitution decides each act that writes a row: the acts typed at the shell and the acts of the programs' rows. It does not decide what the C part that starts the computer does (by the project's own account).
- A refused act writes no row on this cut. The shell says so itself: "This cut writes no row for a refusal."
- One sentence of the first screen is not exact on this stick: "The shell installs nothing and writes no file." Nothing is installed; each written act is also stored as one file in memory.
- The times in the rows end `+00:00` and hold the computer's own clock value as it stands.
- The words "proof of concept" and "work in progress" are on this page and in the release's title; the file's name carries "poc". They are not on the shell's first screen.
- Where the wider rebuilding of the foundation stands is on [`FOUNDATION.md`](https://github.com/kfkchau/AWIG-OS/blob/main/FOUNDATION.md) in the code repository, not on this stick.

The shell names its own limits as you go. Where one of its sentences says "in this cut", it is telling you what this proof of concept leaves out.

## What the public engine of September has and this stick does not

This stick is a rebuild of the deciding part of Awig OS. The mechanisms of the earlier engine are not on it.

| The public engine of September says it does | On this stick |
|---|---|
| Accounts hold keys and sign their acts | No. The stick has no account, and you act as the owner |
| The record is tamper-evident, and a changed character is located | No. The chain of the rows is not checked; the word `hash` gives the hash of the rows for your own check |
| Stored content is locked for its readers | No (the project's notes report, 15 December) |
| Nothing is deleted | Yes, as far as the project's own reading of the code shows: the record only grows while the shell runs, and the end of a grant is a new row; the rows are gone at power-off |
| A handover carries a signed receipt | No. Nothing is signed (the project's notes report, 18 December) |
| A damaged record is repaired to the last agreed point | No (the project's notes report, 15 December) |
| The program checks its own code at its start and records the fingerprint | Partly, in a new form: the shell's start writes 4 rows with a digest over 15 of its files; the digest is compared with no known value. The C part compares its three parts with the digests that the kept record segment names. |
| The engine's record runs on Linux, and its network actions are governed (RELEASES.md) | No. The stick starts the computer itself; a small Linux runs only in a box, for the USB keyboard |
| A record kept on a disk (RELEASES.md, c5-close) | No. The rows live in memory, and nothing is installed |

The rules for these things still stand on the stick, so the shell can answer whether the law allows one of their operations. What is not there is the part that does them.

- The code of this stick is published with it: the `code/` folder of the code repository at the tag `v0.91` is a render of the commit that this stick was made from (with the release tools of a later commit); the image is not made again from it alone. That code holds none of the old Python part's kernel, hosting, observation or subsystem folders; one old file, the host seam, and a few tools stay as they stood. Its code stays under the tag `c7-close`. By the project's own account (15 December), no code of the old Python part is on the stick or runs in its making. The stick carries one kept file, its record segment, whose rows the old part cut earlier.
- The programs are made when the stick is built. A person does not build a new program at the stick's shell (by the project's own account). One program, the clock, writes no rows.
- Not every operation can be exercised: some refuse because the stick's record holds no earlier act that their own check asks for, and a few checks have no reading yet.
- It is slow. The deciding part is written in Python. On the first stick of this round, on the author's laptop, one step of a program took up to 17.4 seconds, a view of the law up to 45.7 seconds, and the word `about` 8.9 seconds. On the author's laptop on 19 December, this stick's own screen showed 8.9 seconds for `about`, 17.5 seconds for `run maze carve` and 46 seconds for a view of the law (the screen's timers, read from the author's film).

## What it needs

Read this list before step 2, which erases the stick.

- A computer you can afford to lose. One processor is used, and the first gigabyte of memory. This release holds no measure of the smallest memory it needs. The lab start of this image on 16 December 2026 ran with 1,024 MiB (`mem_mib` 1024 in the lab's end record), and it printed `DIRECTMAP: COVERS`. On a computer with more than 1 GB of memory the start prints `DIRECTMAP: FAIL (... the direct map does not cover all physical RAM)` and goes on: this kernel maps and uses the first gigabyte only, and the line says that the computer has more.
- An Intel processor: the USB keyboard's road runs the small Linux in a box by Intel VT-x. The stick was shown on one real laptop, an HP laptop with an Intel processor, and not on other computers.
- A USB keyboard, put in a rectangular USB port BEFORE you power on and kept there. The worker waits for it with no limit of time, and the screen shows no line for that wait.
- The keys are read as a US keyboard (the shell's `about` says `The keys are read as a US keyboard.`).
- The box shows the worker one USB controller, of the xHCI kind, and no other kind. A computer whose USB ports hang only on an older kind of controller gives no USB keyboard, even with the processor's virtualization on.
- Two firmware settings: Secure Boot off, and the processor's virtualization on (step 3). Write down how each stands now, before you change it, so that you can put it back when you are done.
- By the project's own account, where the computer's old timer does not tick, no keyboard is read. That is a result too: please file it.
- A USB stick that will be erased. Any removable USB stick of 173,015,040 bytes or more that the write command accepts will do, about 173 MB; the write command refuses a smaller one (`write-stick.sh`, its guard `too-small`).

**What was seen** (observations, apart from the advice above): This cut has been started in the lab, and on 19 December 2026 the author started it on an HP laptop (the author's word) and filmed the start; the screen's line KBD-FIRST names the computer's own keyboard controller as the source of the first key. Which keyboard gave the keys: in the lab every key came by the USB keyboard's road (the lab serial log's lines `BOX-KEYS` and `KBD-KEYS`); on 19 December 2026, by the screen's line `KBD-FIRST`, the first key came from the laptop's own keyboard controller (the author's start, the author's film). These observations do not change the advice above.

## 1. Get the files and check them

The release carries:

- `awig-os-poc-shell-stick-3-DISPOSABLE-MACHINE-ONLY.img.xz` (31.8 MB): the image, packed. Unpacked it is `awig-os-poc-shell-stick-3-DISPOSABLE-MACHINE-ONLY.img`, 173,015,040 bytes.
- `SHA256SUMS`: the hashes of the files of this release, and of the image inside the packed file.
- `write-stick.sh`: the project's own command that writes a stick, for Linux.
- `HOW-TO.txt`: the steps for this image: check the files, unpack and check the image, write the stick (Linux is the tested way), get the computer ready, and the lines to type.
- `LICENCES.txt`: the licence of each part that is not ours, as the part's own Ubuntu package states it, and the full text of each licence those name.
- `SOURCE-PACKAGES.txt`: the exact Ubuntu source package and version of each such part.
- `third-party-versions.txt`: each such part, with the version the lab guest printed.
- `render-af2c7754.tar.gz`: the release's source tree at the commit the image was built from (the rendered public form, built with the release's own render tool).
- `boot-answers.txt`: each typed line of a lab start of this image and the screen's answer, in order.
- `clean-rebuild-output.txt`: the output of the second build of that commit, which gave the same image bytes.
- `probeseg-switched.img` (397,820 bytes) and its `.sidecar`: the stick's kept record segment as a file of its own, which the second build used; the lab serial log's line `SEGMENT-MODULE` prints its sha256 at the start. The sidecar holds four hashes, named `core`, `sealed`, `probetree` and `segment`.
- `lab-records.tar.gz`: the lab records of this image: the lab start that typed the 26 lines (the serial text, the key sender's progress, the end record, the image's sha256 before and after), an earlier start that stopped at the slash key, and the read of the lab guest's package files.

Check the files, unpack the image, and check them all again. In the folder that holds the downloaded files, run these three commands, one after the other:

    tar -xzf lab-records.tar.gz
    xz -dk awig-os-poc-shell-stick-3-DISPOSABLE-MACHINE-ONLY.img.xz
    sha256sum -c SHA256SUMS

The last command prints 30 lines, and every one must end in `OK`: no line may say FAILED and none may be missing. Look by name for three of them: `awig-os-poc-shell-stick-3-DISPOSABLE-MACHINE-ONLY.img.xz: OK` (the packed image), `write-stick.sh: OK` (the write command) and `awig-os-poc-shell-stick-3-DISPOSABLE-MACHINE-ONLY.img: OK` (the unpacked image, checked apart from the packed one). The image's expected sha256 is `793d65e1152099018702dbdc040d2d0049891b443c0f90262be5971f08cea5e8`: it is text to compare by eye with the image's line of `SHA256SUMS`, never a line to type. If a line is missing, says FAILED, or differs, or if a number that you compared by hand on Windows or macOS differs, stop here and do not go on to step 2.

Do not use `sha256sum -c --ignore-missing SHA256SUMS`: it still ends well when a listed file is absent. Do not leave the stop to the write command either: it compares the image with the line of `SHA256SUMS` beside it, but where the list has no line for the image it says so and goes on. The list checks the files against each other; the image is unsigned, so the list does not show who made them.

On Windows, `certutil -hashfile <file> SHA256`; on macOS, `shasum -a 256 <file>`. No one in the project has tried checking or writing this image from Windows or macOS.

## 2. Write it to a stick

The stick is erased.

- **Linux, one command.** Find the stick's device name with `lsblk`, then, with that name in place of `sdX`:

      bash write-stick.sh awig-os-poc-shell-stick-3-DISPOSABLE-MACHINE-ONLY.img /dev/sdX

  It needs bash, python3, lsblk, findmnt, dd, sha256sum and sudo (unless you are root), besides the usual tools. It refuses a target that is not one whole removable USB disk, the disk that holds the running system, a target with anything mounted, a target smaller than the image, and a device name typed back wrongly. It writes only after you type the device name back. It reads the written range back and compares its hash with the image's, and it hashes the first MiB of every other disk before and after. It also compares the image with the line of `SHA256SUMS` beside it, and refuses to write if they differ. Where `SHA256SUMS` has no line for the image, it says so and goes on. In the script's own words it prints `PUBLISHED: SHA256SUMS names $PUB_NAME: EQUAL` or `PUBLISHED: SHA256SUMS names $PUB_NAME: DIFFERENT` followed by the two hashes (`$PUB_NAME` stands for the image's file name). At `DIFFERENT` it refuses with the reason `published-hash` (`the image's sha256 differs from the one SHA256SUMS publishes`), prints `NOTHING WRITTEN` and exits with 7. Where no line names the image it prints `PUBLISHED: no SHA256SUMS beside the image names $PUB_NAME: compare the sha256 printed below with the published one yourself`.
- **Windows.** The project has no write command for Windows. Rufus in DD image mode, or balenaEtcher, writes an image file to a stick; neither has been tried by us with this image.
- **A Mac.** Not covered by this release's tools.

## 3. Two firmware settings

In the firmware setup, turn Secure Boot OFF. The image is unsigned. In the firmware setup, turn the processor's virtualization ON. The USB keyboard's road runs the worker in a box by Intel VT-x. With it off the box does not start. It was shown on one real laptop, with an Intel processor. It was not shown on other computers.

## 4. Start the computer from the stick

Put the USB keyboard in a rectangular USB port BEFORE you power on. Power on, open the firmware's boot menu, and choose the USB stick. The loader's lines come before the C part's lines. In the lab start of 16 December 2026 the lab serial log held, before the shell's own lines, the loader's `GRUB-STARTED`, `GRUB-LOADED-KERNEL` and six `GRUB-LOADED-MODULE` lines, then the C part's lines from `Awig OS body: memory bring-up (no Linux beneath)` to `BOX-START: linux guest entry, stop window 20 s`. No line of them read `FAIL`. The memory line read `DIRECTMAP: COVERS (reported_max=0x000000003fef4000 <= cap=0x0000000040000000)`. Some lines of the `SERVE-ROW` kind end `REFUSED` or `STUBBED`; the line before them names them as `the designed refusal, the stubs`. This is the lab serial log, and it may differ from the laptop's screen and from yours; a line that reads FAIL on your computer is a result: please file it. On 19 December 2026 the shell's first line stood on the screen about 39 seconds into the author's film, which begins at the firmware's boot menu, and the shell printed "started in 6.1 s", its own count of its own start.

## 5. What you will see, and what to type

The first screen is the shell's own. Its first sentence is "This is the part of Awig OS that decides: its gate, its rules and its record." It lists three things to try, then stops with "Press Enter for the next lines, or q to end this answer." Press Enter for its last lines; the last of them gives the shell's start time. Every long answer stops the same way after each screen.

| Type | What it is |
|---|---|
| `?` | The first thing the screen tells you to try. A short line ending in `?` lists the things of that place and asks no gate |
| `CREATE-OP ?` | The second thing to try |
| `CREATE-OP TRY-ME TRY-ME` | One whole act. The gate decides it, and it writes the rows of a new operation: its birth, its region and its grants |
| the same act a second time | A no: a thing is born once. The guide's step 4, "can I break it", asks for it |
| `TRY-ME owner owner ?` | An ask. A whole line ending in `?` asks the gate what it would answer, and writes nothing. Here the answer names the grant that the act above laid |
| `why` | "At a no, the lines after it say why; where they name a rule, the word why shows its rows." |
| `law`, then `may` | The rules in force, and the operations that a rule allows you now |
| `view rule-master` | The law as a view |
| `REVOKE GRANT/VIEW-SERVICE/human GRANT/VIEW-SERVICE/human`, then the same view | The grant that lets a person view is ended, and the same view is refused: no rule allows it |
| `GRANT CAT.human VIEW-SERVICE ROOT.every-thing@human ROOT.every-thing.target@human`, then the same view | The grant is put back, and the view is allowed again |
| `programs`, then `run notes note shop buy milk and bread` | The list of programs, and one step of one program. Its answer says how many rows were decided, and under which rule |
| a line of nonsense | A plain no. A no writes no row on this cut |
| `hash 32103` | The hash of the rows 1 to 32,103, for your own check against a file (see "To check the claim by your own tool" below). It is outside the pass and the fail below |
| `about` | Which Awig OS this is, with the stamp of the image's commit |
| `guide` | "This guide has five steps, one for each question that a tester asks." |
| `end` | Ends the sitting. The last screen says "The rows of this sitting end now." |

The lab start of 16 December 2026 typed 26 lines in all (the list is in `HOW-TO.txt`, step 4) and kept each answer in `boot-answers.txt`. Of the lines in this table it typed `guide`, `about`, `record`, `law`, `may`, `why`, `hash` (without a number), `view rule-master`, the `REVOKE` line and the `GRANT` line, `programs`, `run notes note shop buy milk and bread` and `end`. For the act it typed `CREATE-OP DEMOONE DEMOONE ?`, `CREATE-OP DEMOONE DEMOONE` and `DEMOONE owner owner ?`, with the name `DEMOONE` where this table has `TRY-ME`. It also typed `MEM-GRANT DEMOONE DEMOONE ?`, which was answered `would be refused`. It did not type `?`, `CREATE-OP ?`, `CREATE-OP TRY-ME TRY-ME`, a line of nonsense, the same act a second time, or `hash` with a number.

**Type the act in capital letters.** The names of the record are exact: `create-op try-me try-me` in small letters is refused by its form and writes nothing (the project's account of the author's sitting). Hold Shift for each letter. The shell's own words (`why`, `hash`, `about`, `guide`, `end`) stay in small letters.

**The shortest test, with a record behind it.** In a fresh sitting, press Enter at the first "Press Enter" line. Type `CREATE-OP DEMOONE DEMOONE` once, in capital letters. Press Enter at each "Press Enter" line. Look for three things: `ALLOWED`, the rule `L21/CREATE-OP`, and the words `read back equal` (the lab saw 57 rows). Then type `end`. The lab start of 16 December 2026 and the author's start of 19 December 2026 both typed this act.

`TRY-ME` stands apart: it is the name in the shell's own first screen (`Try: CREATE-OP TRY-ME TRY-ME`), and the table above uses it as the shell's own example. No record shows it typed.

The screen below is the lab's, for `DEMOONE`. These are the lines of the lab start of 16 December 2026 (`boot-answers.txt`, lines 179 to 203 and 935 to 938), which typed `CREATE-OP DEMOONE DEMOONE`: this release holds the screen for that name, not for `TRY-ME`. The row numbers, the times, the hash and the seconds are that start's own; the 2.880 and 24.800 seconds are the lab's figures, not yours. The lab's screen then held:

    ALLOWED
      cite:   L21/CREATE-OP
      by:     membership
      at:     line 106388
      detail: not in force at 106388: none
      made by: owner at line 8518, under event-store
      wrote:   57 rows at lines 106388 to 106444
      line 106388: actor=owner action=CREATE-OP object=DEMOONE rule_cited=L21/CREATE-OP | times 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 | DEMOONE has no plain name yet
      more:     10
    Press Enter for the next lines, or q to end this answer.
      line 106389: actor=owner action=CREATE-RELATIONSHIP object=DEMOONE target=class:operation rule_cited=L21/CREATE-OP | times 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 | DEMOONE has no plain name yet
      line 106390: actor=owner action=CREATE-RELATIONSHIP object=DEMOONE target=space:root rule_cited=L21/CREATE-OP | times 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 | DEMOONE has no plain name yet
      more:     8
    Press Enter for the next lines, or q to end this answer.
      line 106391: actor=owner action=region object=RGN.operation.DEMOONE target=DEMOONE rule_cited=L21/CREATE-OP | times 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 | RGN.operation.DEMOONE has no plain name yet
      line 106392: actor=owner action=holds object=DEMOONE target=RGN.operation.DEMOONE rule_cited=L21/CREATE-OP | times 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 2026-12-16T06:36:11.563000+00:00 | DEMOONE has no plain name yet
      grant:   GRANT/DEMOONE/human  lines 106393 to 106405
      grant:   GRANT/DEMOONE/ai  lines 106406 to 106418
      grant:   GRANT/DEMOONE/program  lines 106419 to 106431
      more:     3
    Press Enter for the next lines, or q to end this answer.
      grant:   GRANT/DEMOONE/system  lines 106432 to 106444
      stored:  w106388-106444.rows, 57 rows, read back equal
    No act of this cut ends an operation.
    time: 2.880 s

and, after `end`, the last lines of the lab's whole sitting of 26 typed lines. They are not what a short test shows: the hash is of the rows 1 to 106485, which is 41 rows after the act (the act ended at row 106444):

    The rows of this sitting end now.
    the hash of the rows 1 to 106485: 25c980a62430de289c57342a59e257d032b70c4261de28ff4dd259e1a8555424
    It covers the rows, not the names files.
    time: 24.800 s

**A pass:** the first screen appears, your keys are read, the act is answered as allowed with its rule named, and the answer says the rows were stored and read back equal. **A fail:** a black screen, a stop before the first screen, or a first screen that reads no key. Each of these is a result. Please file it.

**The lab's account.** In the project's lab: On 16 December 2026 (the times in its rows read `2026-12-16T06:36:11.563000+00:00`) the lab started this exact image in a virtual machine (the lab serial log's loader lines name `UEFI QEMU QEMU USB HARDDRIVE`) with 1,024 MiB of memory (`mem_mib` 1024 in the lab's end record). That lab start typed the 26 lines of `HOW-TO.txt` step 4 and kept each answer in `boot-answers.txt`; the act `CREATE-OP DEMOONE DEMOONE` was answered `ALLOWED` and wrote 57 rows, and the screen said `stored:  w106388-106444.rows, 57 rows, read back equal`. In the lab every key came by the USB keyboard's road (the lab serial log's lines `BOX-KEYS` and `KBD-KEYS`): `BOX-KEYS: keys-handed=1513 keys-dropped=0 ready=1` and `KBD-KEYS: keys=0 ready=0 pointer-bytes=0`. The image's sha256 was equal before and after that boot (`lab-records.tar.gz`, `lab-records/boot-1/image-sha-before-after.txt`). An earlier lab start of the same image stopped at the slash of the line `REVOKE GRANT/VIEW-SERVICE/human GRANT/VIEW-SERVICE/human`: the lab's key sender had no key named for the slash and sent none for 30 seconds. It was stopped and the image was unchanged; the sender's key table was given the slash and the at sign for the start that is kept.

**To check the claim by your own tool.** The guide's step 5 is the shell's own check: type `hash 32103`. The shell prints the SHA-256 of the record's rows 1 to 32,103. To check that figure by your own tool, unpack `render-af2c7754.tar.gz` from this release and hash the file of 32,103 lines inside it: `sha256sum render/experiment/shell/copy/candidate-founding.lines`. Read from the archive on 19 December 2026, that file's SHA-256 is `ba1b38747db82937918af8607b94e33ba454b078d47dccfe7f36014631a2c9ad`. No one has typed `hash 32103` on this image and compared the two yet: the lab start and the author's start both typed `hash` without a number. If yours differ, that is a result: please file it. This check is outside the pass and the fail above.

**Four checksums, not to be mixed.**

- The file's: the sha256 of `candidate-founding.lines`, the file of 32,103 lines inside `render-af2c7754.tar.gz`, given above.
- The shell's rows: what `hash 32103` prints in the shell. It is to be compared with the file's.
- The sitting's: the hash that the screen prints at `end`, over the rows of that sitting up to its end (`the hash of the rows 1 to 106485` in the lab's sitting, above). It is a different check from the other three.
- The image's: the sha256 of the unpacked image, in step 1.

## 6. End the sitting and report the result

Type `end`, and wait for the sitting to end. Note the last screen before you power off. If keys never work, note the stage it reached and how long you waited, and switch the computer off as the machine allows. Take the stick out, put the two firmware settings back as you wrote them down, and then [open a report](https://github.com/kfkchau/AWIG-OS/issues/new?template=poc-stick-report.md). It asks for the image hash you checked, the computer's make, model and processor, the firmware mode and the two settings as you set them, which keyboard gave the keys, the last stage it reached, the act you typed and the first lines of its answer, whether `read back equal` showed, the last line on the screen, and how long you waited before the shell. Each report becomes one dated row in the list of machines on [`STATUS.md`](https://github.com/kfkchau/AWIG-OS/blob/main/STATUS.md), with your handle if you want it there.

## 7. What it was built from

The image was built on 15 December 2026 from commit `af2c775428fd02bc0d0763d5e97f6d491ad1bfca` of the private development repository. That number cannot be looked up from here: treat it as a stamp. `render-af2c7754.tar.gz` is the release's source tree at that commit (the rendered public form, built with the release's own render tool). A second build of that commit gave the same image bytes: `clean-rebuild-output.txt` records that the image of the second build and the kept image were compared byte by byte (`cmp`) and are `BYTES-EQUAL`, both with sha256 793d65e1152099018702dbdc040d2d0049891b443c0f90262be5971f08cea5e8, and that the second build used the same commit and the same kept segment. A build from this unpacked source tree was not shown. The `code/` folder of the code repository at the tag `v0.91` is a later render of the same commit: one more test is on its skip list, and four of its files differ from this archive (`FREEZE.txt`, `RELEASE-TESTS-MANIFEST.json`, `RENDER-STAMP.json` and `tests/RELEASE-SKIP-LIST.txt`); every other file is byte-equal (by the project's own account, 19 December 2026).

Other people's programs on the stick:

- GRUB 2.12-1ubuntu7.3, as two programs: the loader for UEFI and the loader for old BIOS. The version strings of the UEFI program are in the image (`third-party-versions.txt`); the BIOS loader was written by `grub-mkimage` and `grub-bios-setup`, and `SOURCE-PACKAGES.txt` gives the lab guest's grub packages with equal versions. Source: Ubuntu's `grub2` and `grub2-unsigned` source packages, version 2.12-1ubuntu7.3 (`grub2-unsigned` for the UEFI program's `grub-efi-amd64-bin`; `grub2` for `grub-common` and the BIOS loader).
- Ubuntu's Linux kernel 6.8.0-134-generic with five of its driver files (hid, usbhid, hid-generic, xhci-pci-renesas, xhci-pci): the worker, which this stick runs in a box. Source, as `SOURCE-PACKAGES.txt` names them: `linux-signed` 6.8.0-134.134 for the kernel image and `linux` 6.8.0-134.134 for the five driver files (that file does not say that `linux-signed` holds the kernel code).
- The GNU C Library 2.39. Source: `glibc` 2.39-0ubuntu8.13.
- Python 3.12.3 with its standard library, as Ubuntu's package ships it. Source: `python3.12` 3.12.3-1ubuntu0.18.
- Thirteen libraries (as projects) beside Python. Twelve are files of their own: OpenSSL 3.0.13 (source `openssl` 3.0.13-0ubuntu3.18), zlib 1.3 (`zlib` 1:1.3.dfsg-3.1ubuntu2.3), expat 2.6.1 (`expat` 2.6.1-2ubuntu0.9), SQLite 3.45.1 (`sqlite3` 3.45.1-1ubuntu2.12), bzip2 1.0.8 (`bzip2` 1.0.8-5.1ubuntu0.1), xz 5.4.5 (`xz-utils` 5.6.1+really5.4.5-1ubuntu0.4), ncurses 6.4 (`ncurses` 6.4+20240113-1ubuntu2.2), readline 8.2 (`readline` 8.2-4build1), libffi (`libffi` 3.4.6-1build1), GDBM (`gdbm` 1.23-5.1build1), Berkeley DB (`db5.3` 5.3.28+dfsg2-7) and libcrypt (`libxcrypt` 1:4.4.36-4build1). The thirteenth, libmpdec 2.5.1, is compiled into Python (source `python3.12` 3.12.3-1ubuntu0.18).

In the lab guest (Ubuntu 24.04.4 LTS, read on 16 December 2026) the kernel, the five driver files, the files of Python's bundle and its 1082 files of the standard library were each compared with the guest's own file of the same name and were equal (`third-party-versions.txt`). GRUB's two start programs are equal to no single file of Ubuntu: they were made by GRUB's own tool from the guest's GRUB modules, with a short start text of this project inside, and no line of GRUB's code is changed (by the project's own account). Each source named above is the Ubuntu source package of that name and version, as `SOURCE-PACKAGES.txt` gives it; no source package is attached to this release. Ubuntu publishes each one under that name and version, and Launchpad lists them at `https://launchpad.net/ubuntu/+source/<name>/<version>` (each page answered on 19 December 2026). The project downloaded none of them and has not tried the fetch. The author also provides the source on request. `SOURCE-PACKAGES.txt` names the package of each part, `LICENCES.txt` holds the licence of each part, and `third-party-versions.txt` gives each version and how it was read. `SOURCE-PACKAGES.txt` names a source package for each of its 27 component groups (its section 4: components without a source package line, none); this release does not say that no other part is on the stick.

---

© Kelvin Chau, 2026 · This document: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
Part of the [Awig OS](https://github.com/kfkchau/AWIG-OS) project.
