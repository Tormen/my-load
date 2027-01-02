# my-load

`my-load` shows what loaded this Mac: who used its CPU, its memory and its disks, since when. A collector
measures once a minute (`EVERY`), as root (a LaunchDaemon that `my-load --install` sets up), and keeps one line a
minute; `my-load` only reads those lines -- it starts no `ps`, so it answers in a sandboxed session too, and about
a time that is over.

```sh
my-load                      # right now, and the past 24 hours
my-load 1h                   # right now, and the past hour
my-load 6h                   # the last 6 hours
my-load 10:41-10:45          # today, between two times
my-load 2026-12-07           # that day
my-load 2026-12-07 10:41-10:45
my-load 2h suite             # every what whose name holds "suite"
my-load explain              # why the last hour's load was what it was
my-load explain 2026-12-07 12:50-00:20    # an end before its start: the next day's
my-load last                 # the newest record, its one JSON line (for tools)
my-load budget -V            # the CPU budget: in use, free, what runs, what waits
my-load run --cores 8 "suite my-tm" -- ./my-tm --run-tests   # starts once 8 cores are free
```

**A what** is the name a process counts for. my-load asks each `NAMERS` command (my-ai's: `my-ai load-whats`;
my-rollout's: `my-rollout load-whats`) for the first four kinds and names the rest itself:

| kind | what | which processes |
|---|---|---|
| suite | `suite <tool> (<what ran it>)` | a `--run-tests` and all it starts, whatever their parent (they carry its test's folder) |
| session | `session <name>` | a session's harness and every command it runs |
| my-ai | `my-ai's supervisors`, `the scheduler`, `a status line's my-ai` | my-ai's own, by their job |
| step | `step <folder>` | a rollout step's `cmd.sh` or `check.sh` and all it starts |
| tool | `<program>` | any other program below none of these, by its name: `rsync`, `git` |
| system | `<program>` | the same, of a user that is no person's (root, `_spotlight`): `mds_stores`, `bztransmit` |

Each number is of the whole machine: 100% is every core busy for the whole minute. CPU a process's children used
before they ended counts for that process's what, less what a minute before had counted already under the child's
own: every second counts once, so the whats and `not seen` add up to the machine's busy share. A process already
running before the last look yet absent from it counts 0 for that minute (never its whole life); what is still
measured above the busy time (`collect`'s line says both: `busy 50% (charged 120 of 60 CPU-s)`) is scaled down
to it. What the collector could not charge to anyone -- a process whose
parent ended with it between two looks -- is the row `not seen`: the machine's busy time less everything charged.
A record on disk whose whats charge more CPU than the machine was busy (e.g. written before 0.12) or more disk
bytes than the disks moved (e.g. a counter underflow near 2^64) is left out of the ranking and the timeline's CPU
and disk columns, and counted in a line under the ranking; the collector drops per-process byte counts above what
the disks moved and bounds sums to the disks' totals so no new record carries one.
A minute's whats under 1% of a core, none of their processes in disk wait, are summed into the row `the rest`
(about 580 of 600 on a quiet minute); the ranking lists both sums last, with no `since`. A namer that failed or took over `NAMER_TO` is said in that minute's row; its processes are then named by program
and user.

**Now** opens every view whose span ends now (no `<SPAN>`, or `1h`, `2d`), from the newest record: the load and
what it is made of -- processes running (R) and in disk wait (U) -- the whats that carry it, each with its
processes in disk wait, its CPU and its commonest command with that command's commonest parent (the parent's
parent too when the parent is a shell or python: a storm of one short-lived helper is named by who starts it), and
the listing time of every volume. A newest record older than two `EVERY` is said instead: the collector is not
running.

**The timeline** has a row per minute, per hour over the default 24 hours: the smallest of 1, 2, 5, 10, 15, 30
minutes, 1, 2, 6 hours and 1 day that gives 30 rows at most. A row has the load (of several records: its average /
its peak), the machine's busy share, the most processes in disk wait at once, the what that carried the most of
the load with its share -- a what's load is the cores it kept busy plus its processes in disk wait -- and the
slowest listing that took more than a second -- the collector lists, and times, every mounted volume's root and
each `VOLUMES` folder. **The ranking** has a row per what: its average and its peak share with the minute of the
peak, `since` -- the minute from which it has been above 1% without a break, which may lie before the span -- its
CPU seconds, its memory at its peak, and the bytes it read and wrote. **The disks** block has a row per disk that
moved more than 1 MB/s: read and written, and the what that moved the most of it. With a `<WHAT>`, the timeline is
that what's alone.

**`my-load explain [<SPAN>]`** says why the load was what it was. Its first lines are the verdict: the load's range
and, at its peak, how many threads were running (state R) and how many in uninterruptible wait (U: a disk, nearly
always). More waiting than running is `waiting on disks, not CPU`; more running than cores is `more to run than
cores` when CPU busy is at least 50% (or unknown), else `runnable, not CPU-bound` (never contradicting a low busy
share, as under memory/swap pressure or stalled spawns); neither is said as the counts alone. Non-zero swap and
memory pressure (`mem_level >= 2`) appear beside the counts and in the span summary. Then, of the processes that
ran or waited:
- **a row per command** -- the processes of one program, user, what and volume, shown with the words their
  commands share and `...` where they differ (`doveadm fetch ... mailbox ai`): the most at once and when, the
  minutes it was there, its oldest process's age; below it the user, the what and the volume. A process's volume
  is the mounted volume a path among its arguments lies on, else its working directory's.
- **a row per volume**: the most processes on it at once, and the slowest listing of its root.
- **the processes older than an hour** at the peak: `find -x /Volumes/backup/horse  root  5h26m`.
- **a row per user** with CPU or a process that ran or waited: its processes, its CPU share, how many of them ran
  or waited.

`-V` adds every user, and each such process of the peak minute: pid, parent, user, age, state, what it waits in (`ps`'s `wchan`),
its parents' programs up to launchd, and its command.

A minute the collector did not run -- the Mac asleep, or too loaded to start it -- has no row, and the first line
says how many are missing. `-V` adds the whats under 1%, the memory level and the swap of each row.

**The records** are `DATA_BASE_DIR/my-load/<YYYY-MM-DD>.jsonl` (written by root, readable by every user), a line a
minute, appended in one write; a line cut by a power loss is skipped and said. A day that is over is compressed
(`.jsonl.gz`); days older than `KEEP` are removed. A record is about 13 KB, 1.2 KB compressed: 18 MB for today
and under 2 MB a kept day (ada, 2026-12-14; a minute with many processes in disk wait keeps each of their whats,
and weighs more).

**The CPU budget** keeps my-* work from crowding a Mac: `CPU_MAX` (`67%` of the cores, say) is what the work
`my-load run` starts may use at once. `my-load run [--cores N] [--priority P] <WHAT> -- <COMMAND>` takes a ticket
in `<records>/run` and waits in line -- the higher priority first (0-99, default 5: my-ai's levels), then the
oldest; a request that fits beside what runs still waits behind an older one that does not -- until what runs plus
its `N` cores (default 1) fit, or until no run that asked cores is left; then it becomes `COMMAND` (same pid,
`COMMAND`'s exit status). `--cores 0` asks no room: that run starts at once, and only its measure counts. While a
run waits it says so on stderr, once:

```
my-load: waiting for 8 cores (in use 9.4 of 12.1, CPU_MAX 67% of 18), first in line, since 18:39:02
my-load: started after 2m14s (in use with it 9.6 of 12.1)
```

What runs counts as its `--cores`, or as the collector measured it: each minute the collector charges every process
to its nearest ticket ancestor and writes each ticket's cores to `<records>/measured.json`; that figure counts once
the ticket was granted before the measured minute began and the measure is under two `EVERY` old. So a session
started with `--cores 0` counts what it really uses, and a run inside a run counts once, in its own ticket. Nobody
waits on 0-core runs alone, though: they promise no end, so beside them a request for the whole budget would never
start. Their measured use can then push the total past `CPU_MAX`, into the cores it leaves free.
**Memory counts too:** while the swap in use is over `SWAP_MAX` (`8G`), memory is full and no cores fit -- a run
that asks cores then waits while another such run runs, so a full memory leaves one at a time, never none (swap,
once used, can stay high for hours). The swap is the collector's, written with each measure into
`measured.json`; a measure two `EVERY` old says nothing of memory. The waiting line then names it:
`my-load: waiting for 4 cores (in use 4.0 of 12.1, CPU_MAX 67% of 18, swap 9.1 GB over SWAP_MAX 8G), ...`. A
ticket counts only while its process runs with the start and the user it was written with: a run that died, or a
pid reused, holds nothing, and the next `run` removes its file. Ctrl-C while waiting gives the place up (rc 130).
A tickets' folder `run` cannot take a ticket in -- none (`ERROR 043`), not as `--install` makes it (`ERROR 048`),
or one this user may not write -- is my-load's fault, not `COMMAND`'s: `run` becomes `COMMAND` at once, untracked,
with one line on stderr, `my-load: WARNING: started untracked, outside the CPU budget -- ERROR 048: ...`; `budget`
keeps refusing, so whatever reads it sees the fault.
`my-load budget` prints the budget as one JSON line for tools -- `room` is the cores a `run` of priority 5 would
get at once, `swap` the collector's last (`null`: no measure under two `EVERY` old) and `swap_max` `SWAP_MAX` in GB
(`null`: memory not counted) -- and `-V` as a table under a header that says `room` and, while memory is full,
why; the view's `now` block gets a `budget` line. Without `CPU_MAX` every `run` starts
at once and takes no ticket, so it needs no `--install`.

**fseventsd is restarted when it holds too much memory.** macOS's file event service can start to grow and then
never stops: at 33 GB it filled a Mac's swap, and all that waits on the budget stood still. With
`FSEVENTSD_MEMORY_MAX` set (`500M`), the collector looks at it each minute, and over that size it records the full
message queues (`lsmp -a`: whose owner does not read what it is sent), ends it with TERM, with KILL when it still
runs 30 s later, and waits for the one launchd starts in its place. A program that watches folders may miss the
changes of that moment, and on macOS a launchd job with `WatchPaths` or `QueueDirectories` loaded before the
restart can stop firing until it is reloaded (observed on ada, 2026-12-31: a `WatchPaths` daemon stayed dead until
`bootout` + `bootstrap`). Once the new `fseventsd` runs, my-load reloads every loaded, idle LaunchDaemon in
`/Library/LaunchDaemons` that has `WatchPaths` or `QueueDirectories` and neither `RunAtLoad` nor `KeepAlive`;
running, `RunAtLoad`, `KeepAlive` and per-user LaunchAgent watching jobs are left alone, counted in `collect.log`
and listed in `<records>/fseventsd.json` so they can be reloaded by hand if their watches stop. It happens once in `FSEVENTSD_RESTART_PAUSE`: grown again within it, one mail goes out
through `WARN_COMMAND`, and the next restart comes by itself when the pause is over. What makes it grow is not
known: this treats the symptom. The last 50 restarts are in `<records>/fseventsd.json`, before and after; the view
and `explain` show those of their span:

```
fseventsd restarted 2026-12-30 22:00: 33.0 G, swap 19.3 GB -> 7 M, swap 3.7 GB (TERM, pid 312 -> 4711)
```

## Setup

On the Mac to watch, as root: `my-load --install` -- the collector's LaunchDaemon (`my-load.collect`, every
`EVERY`; `EVERY = 0` removes it), the records' folder and the tickets' folder `<records>/run` (mode 1777, like /tmp:
every user's `run` puts its ticket there, and can remove only its own); a second run changes nothing. The collector
serialises on `<records>/collect.lock` with a kernel `flock`, so a collector killed mid-run releases its lock at
once and the next minute's run takes over without waiting; every line the collector writes to
`LOG_BASE_DIR/my-load/collect.log` carries a local `YYYY-MM-DD HH:MM:SS` timestamp. my-load
needs only the owner's, the group's and the sticky bits: a site that closes its data tree to others (the house's
my-fix-permissions: `chmod o-rwx /var/lib/mine -R`, which leaves `run` 1770) keeps that, and `--install` leaves it. The job runs the collector
through my-fda's launcher `my-fda-my-load` (created when there is none): without Full Disk Access macOS refuses the
listings of `/Volumes`. Its grant is a click in System Settings, so `--install` runs `my-fda add` when someone is
at the terminal, else says the command -- as root, at the Mac's screen (Screen Sharing works) -- and exits 1
while the launcher has no grant. A launcher that runs another program is never rebuilt (a rebuild loses its
grant): the job then runs `my-load` itself, and `--install` says how to rebuild it. A tool that names
processes registers its namer from its own `--install`, as root: `my-load namer add "my-ai load-whats"` puts the
command into `NAMERS` of the LOCAL config once; it refuses while no user would run it (`NAMER_USER` empty and
site.conf names no `MY_USER`). `my-load namer`, as any user, lists `NAMERS` as the next collection runs them, one
command a line, so that `--install` can check its add at once (`last` shows a namer only after a collection).
`my-load --test-mail`, as root, sends one test warning through `WARN_COMMAND` just as the collector sends a real one.

The config, `my-load.conf`:

| Key | Default | What it does |
|---|---|---|
| `EVERY` | `1m` | how often the collector measures (its job's interval); `0` no collector, `my-load` then says so |
| `KEEP` | `14d` | the days of records kept |
| `CPU_MAX` | empty | the CPU budget: the share of the cores (`67%`, from `1%` to `100%`) the work `my-load run` starts may use at once; empty: no budget, every `run` starts at once |
| `SWAP_MAX` | `8G` | the swap in use (whole GB) over which memory is full: a `run` that asks cores then waits while another such run runs; empty: memory not counted |
| `VOLUMES` | empty | more folders listed at each measurement, beside every mounted volume's root: the time a listing takes is what a hung disk looks like |
| `NAMERS` | empty | commands that name processes, one a line: each reads a JSON line per process (pid, ppid, user, start, command) and prints `<pid>` TAB `<kind>` TAB `<what>` for each it knows; the first to name a process wins |
| `FSEVENTSD_MEMORY_MAX` | empty | the memory (`500M`, `1G`) over which macOS's file event service is restarted; empty: never |
| `FSEVENTSD_RESTART_PAUSE` | `6h` | the time after a restart of it in which it is not restarted again |
| `WARN_COMMAND` | empty | the command that gets a warning as a whole mail (`Subject:` line, empty line, text) on its stdin and exits 0 once it took it; empty: a warning is in the collector's log only |
| `NAMER_USER` | empty | the user every namer and `WARN_COMMAND` run as (never root); empty: site.conf's `MY_USER`, the machine's main user |
| `NAMER_TO` | `10s` | how long one namer may take |

## For a tool: the site's prefix

A my-* tool's unattended work -- a launchd job, a daemon -- enters the CPU budget through site.conf's
`LOAD_CONTAINER_PREFIX` (this site: `/LINKS/bin/my-load run --cores 0`): the tool runs `<prefix> "<WHAT>" -- <COMMAND>`,
WHAT naming the work (`my-docs send`). Unset, empty, or no site.conf: COMMAND runs bare, nothing said, and the tool
needs no my-load. The tool looks the first word up on the PATH the job will run with -- launchd's own
(`/usr/bin:/bin:/usr/sbin:/sbin`) unless the job sets one, never the installing shell's -- and writes the path found
into the job; an absolute first word is used as is (this site's, since launchd's PATH has no my-load); not found there: COMMAND runs bare, with one WARNING naming the key. The value is words split on
blanks, no quoting. A tool's own config may set the same key: it wins (`""` takes that tool out; a heavier job asks
room, `my-load run --cores 2`). What someone types at a terminal is never wrapped.

```
$ my-docs --install          # site.conf sets the key
 >>> the intake job: would write local.my-docs_intake --
     `/LINKS/bin/my-load run --cores 0 'my-docs send' -- /opt/my-docs/bin/my-docs send` ...
$ my-docs --install          # set, my-load not on the job's PATH
my-docs: WARNING: LOAD_CONTAINER_PREFIX names my-load, not on the job's PATH -- the intake job runs outside the CPU budget
```

## Learned

### 2026-12-30 22:14  #FROM:my-load's own minute records of fseventsd (an 18-core Mac, Darwin 27.0.0)

- It starts to grow within one minute and never stops: 2026-12-22 04:53 59 MB, 1.7 GB after 1 h, 26 GB after 19 h;
  2026-12-29 23:02 73 MB, 418 MB after 7 min, 2 GB after 1 h, 33.6 GB after 23 h, its CPU over 100% from the third
  hour on.
- Ended by hand at 33 GB: the new one held 7.5 MB, the swap went from 19.3 to 3.7 GB, memory pressure from 2 to 1.
- A listener on `/` stopped for 4 minutes did not make it grow: a program that does not read is not enough alone.

What follows for my-load: the healthy sizes seen (7-73 MB) lie far below `500M`, and a growth passes it within
some ten minutes.

### 2026-12-24 12:58  #FROM:`proc_pid_rusage` and `sysctl KERN_PROC` on own test processes (ada, Darwin 27.0.0, as me)

- An ended child not yet reaped still answers `proc_pid_rusage` with its own and its children's CPU; its parent's
  `ri_child_*` rises only at the reaping, and then by the child's whole life (own 0.2 s + its child's 0.3 s: +0.50).
- A parent that ignores SIGCHLD gets each ended child's CPU TWICE in `ri_child_*` (0.4 s: +0.80, 0.7 s: +1.40); one
  that waits (`waitpid`, `wait4`, `waitid`) gets it once. Such a parent has the flag 0x40000000 in `kinfo_proc`'s
  `p_flag`: 3 of 818 processes did (screensharingd, its agent, UserEventAgent), launchd not.

What follows for my-load: launchd's figure holds the whole life of everything it reaps, so the collector takes off
what it had counted of an ended process wherever in the tree that shows up; macOS's own double count is left to
the scaling down to the busy time.

### 2026-12-17 01:02  #FROM:,rollout/2026-12-17_005655_my-load_harness-measure-ada/ada.me.log@a62ad0bd06 (ada, 18 cores, as me, load 9.5 at its start)

- A child of a process that called `setpriority(PRIO_DARWIN_PROCESS, 0, PRIO_DARWIN_BG)` runs at pri 4 too (sh 4,
  its ps 4; plain 20 / 20).
- 18 busy threads for 10 s beside a foreground spinner and a 1 ms sleeper (no harness, then each one):

  | harness | burners' work | spinner (share of idle) | per-CPU busy % (cores 0-5, 6-11, 12-17) |
  |---|---|---|---|
  | none | 1.00 | 0.59 | 99-100 everywhere |
  | `taskpolicy -b` | 0.18 | 1.08 | 65-69, 40-45, 79-83 |
  | `taskpolicy -c background` | 0.15 | 1.05 | 24-27, 93-95, 79-82 |
  | `taskpolicy -c utility` | 1.10 | 0.60 | 99-100 everywhere |

  The sleeper woke 5.7-8.0 ms late (median) in every case, idle included (7.4): its timer was coarse, so it shows
  nothing about responsiveness.
- my-load 0.5's suite (35 tests), once each, with the host at load 18 after the burn: plain 2.2 s, `-b` 12.1 s
  (5.56x), `-c background` 6.6 s (3.03x), `-c utility` 3.2 s (1.46x); every run 104 passed.

What follows for my-load: background priority (`-b`, `-c background`) protects foreground work fully and costs a
suite 3-5.6x on a busy host; the utility clamp costs 1.46x and protects nothing. Design 1's rule (the strongest
harness at most 1.5x plain) would pick utility on time alone. Measured, it is no stronger than none, so `run`
sets no harness (question #8).

### 2026-12-14 22:06  #FROM:,rollout/2026-12-14_211008_my-load_cpu-clusters-look-ada/ada.me.log@e962e8e2dd (ada, Mac17,14, Apple M5 Max, as me)

- `sysctl hw.nperflevels` is 2: `perflevel0` "Super", 6 cores; `perflevel1` "Performance", 12; no third level. The
  chip has no efficiency cluster.
- `ps -o pri,nice` of a shell and of its child: plain 20 / 20; under `taskpolicy -b` 4 / 4; under `taskpolicy -c
  background` 4 / 4; under `taskpolicy -c utility` 20 / 20. nice stays 0 under each. Background priority reaches the
  child; the utility clamp does not show in `pri` at all.
- my-rollout's `auto --daemon` (root), its Pythons, my-ai's sessions (`my-ai-run`) and its publish jobs all ran at
  pri 20, nice 0: no my-* work runs at a lower priority today.
- Of 825 processes, 345 ran at pri 4 (the system's own background work), 264 at 20, 216 above 20 (31 to 97).

What follows for my-load: where background work runs on a chip without efficiency cores, and what `-c utility`
does, `ps` cannot show -- design 1's slice 0b measures both (per-CPU ticks under load).

### 2026-12-14 11:27  #FROM:`my-fda --help` (my-fda 0.9, b79e321)

- `my-fda create [<NAME>] <TARGET>` builds `/Library/PrivilegedHelperTools/my-fda-<NAME>` (root:wheel 755), which
  runs TARGET as root with all its arguments; never over an existing one: a rebuild loses its grant.
- `my-fda launcher <NAME>` prints the launcher's path, a TAB and the user it runs TARGET as, else nothing and rc 1;
  it needs no root. Every other command needs root, from a Terminal that has Full Disk Access itself.
- `my-fda add <PATH>` puts PATH into the Full Disk Access list switched off and opens the pane: macOS grants only on
  a click there; it then checks that it is on.
- `my-fda status [<NAME>]` names each launcher's target, whether it is current, its grant and the job that runs it;
  `test <NAME>` starts that job through launchd, the only run that proves the grant.

What follows for my-load: `--install` asks `launcher`, creates the launcher once, reads `-V status` for its target
and grant, and runs `add` only with someone at the terminal.

### 2026-12-14 04:11  #FROM:,rollout/2026-12-14_034338_my-load_load-look/probe.py@65cc04b354 (an 18-core Mac, root, Darwin 27, Python 3.15.3)

- `proc_pid_rusage` (rusage_info_v4, through ctypes) answers for every pid as root: 757 of 757.
- `proc_pidinfo(PROC_PIDVNODEPATHINFO)` gives the working directory of 750 of 757 pids as root, none empty; the
  7 others ended between the pid list and the call (errno 3, ESRCH).
- The CPU times in rusage_info are mach ticks, not ns: `mach_timebase_info` is 125/3, so seconds = ticks x 125/3
  / 1e9. Read that way pid 1 shows 16652.7 s beside `ps`'s 277:31.34 (16651.3 s); read as ns it is 400 s.
- `ri_child_user_time` + `ri_child_system_time` of a shell rose by 2.01 s after a child that burned 2 s ended, and
  by 2.02 s for a grandchild (reaped by the child, the child by the shell): an ended descendant's CPU reaches its
  reaper's ancestors once it is reaped.
- `ri_diskio_byteswritten` matched a child's 64 MiB written with fsync exactly (67.1 MB); `ri_diskio_bytesread`
  showed 0.3 MB after it read the same file back with F_NOCACHE. My guess, not proven: the read was served from
  pages still cached by the write, so the counter counts only reads that reached the disk.
- `ri_phys_footprint` is `top`'s MEM: 7.7 MiB beside 7840K, 13.8 MiB beside 14M, 24.6 MiB beside 25M.
- `host_statistics(HOST_CPU_LOAD_INFO)` through ctypes works: busy 34.9% over two readings beside `top -l 2`'s
  35.0% (26.81% user + 8.18% sys); the ticks count 100 a second per core (18 cores).
- `iostat -Id` with no device named shows only four disks (disk0, disk10, disk13, disk16): the devices wanted must
  be named. A volume's device is `diskutil info`'s "APFS Physical Store"; for an AppleRAID mirror that is the
  set's own disk (a mirrored volume: disk15s1 -> disk14, the set of disk8s2 and disk13s2).
- `ioreg` IOBlockStorageDriver "Statistics" exist for a RAID set itself (disk14: read 1263.89 GB, written 404.03
  GB) as for each member (634.35 and 634.11 GB read, 404.03 GB written each): a mirror's writes are each
  member's, its reads about their sum. In `ioreg`'s tree the set's entry sits under each member, so it is listed
  twice.
- One whole look (libproc on every pid, a `ps` of 770 rows, the ticks, `iostat`, a listing of each volume) cost
  0.04 CPU-s (0.01 own, 0.03 children) and 0.05 s wall.
- Load against the states at one instant, three times a minute apart: load1 18.95 / 12.70 / 13.23 beside R+U
  processes 7 / 5 / 7 and R+U threads 6 / 12 / 8; no process or thread was in U. Threads came nearest once (12
  beside 12.70); one instant a minute does not follow the load's one-minute average closely.
- my-rollout masks a run of 8+ digits in a step's log as an account number: `iostat`'s transfer counts and the
  RAID sizes came out as "...". A probe whose log is its result prints large counts with separators.

What follows for my-load: the collector reads CPU per process and its ended children from `proc_pid_rusage`
(ticks x timebase), the working directory from libproc, the machine's busy seconds from `host_statistics`, and
each volume's bytes from `ioreg`'s Statistics of its physical store (not `iostat`); a look a minute costs about
0.04 CPU-s. The verdict counts threads, as the design says; it is one instant a minute.
