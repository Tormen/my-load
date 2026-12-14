# my-load

## Learned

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
