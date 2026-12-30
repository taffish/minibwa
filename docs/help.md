Minibwa 0.7-r1   |   native version 0.7-r421

Usage: taf-minibwa minibwa COMMAND [OPTIONS] [FILES...]

  taf-minibwa --help                   Show this wrapper guide
  taf-minibwa --version                Show the package version
  taf-minibwa --compile minibwa version
                                       Preview the generated shell command
  taf-minibwa -- --help                List all native commands
  taf-minibwa minibwa version          Print the native version
  taf-minibwa minibwa map --help       Show mapping options

Keep the second word minibwa. A leading word selects an executable even
after --. For example, a bare index selects an executable named index.
The native top-level version command is version. A bare --version after
the separator is an unknown native command.

Use simple file names without spaces or shell metacharacters. Core 0.13.0
joins command words for the shell. Ordinary outer quotes alone can still
let a space split the prefix and send output to a different file. Inspect
--compile before running. Supply trusted arguments only.

Files and examples

Work in a fresh writable directory mounted by the wrapper. Supply your
own FASTA in.fa and FASTA or FASTQ queries such as q.fa. No database or
sample files are supplied. Compressed inputs may use gzip.

  taf-minibwa minibwa index in.fa
  taf-minibwa minibwa getref in.fa.l2b
  taf-minibwa minibwa map in.fa q.fa

Index writes in.fa.l2b and in.fa.mbw. Check both files. getref prints the
stored sequences in FASTA format. map takes the common prefix and emits
SAM to stdout. Diagnostics go to stderr. Check record names and counts.

  taf-minibwa minibwa index -t1 in.fa db
  taf-minibwa minibwa map -o fresh.sam db q.fa

The second example uses a separate prefix and writes SAM to fresh.sam.
Use two query files for pairs, or - for a query stream. With map, -f
selects PAF. The -l indexing path is available.

index --meth writes .l2b, .mbw and .meth.mbw under one prefix.
Ordinary map reads .l2b and .mbw.
map --meth reads .l2b and .meth.mbw.

mem accepts a subset of the old bwa-mem interface and silently ignores
options such as -A. Use map for explicit settings. With -x sr, request
--adap=no explicitly if you need to disable adaptation.

Protect inputs and check results

  * Use new prefixes and new output files. Index files can be replaced
    separately. A blocked write can leave only one new member with exit
    0. Reusing a prefix can leave an old .meth.mbw. After any failure,
    rebuild the whole set under a new prefix and verify readback.
  * After loading the index, map and mem open the -o file before the
    queries. If a query file is missing, default SAM output can leave
    only the header in an existing file. PAF output from map -f can
    truncate it to 0 bytes. Both can exit 0.
  * A missing output directory may leave no file and no error message.
    Writing through a symlink or hard link can destroy the original.
    Never reuse an input path, alias or valuable file for -o or shell
    redirection.
  * Exit 0 can accompany these failures, usage, bad map options or
    presets. index can ignore an unknown option. Check stderr, file
    contents and expected record counts. Missing or invalid indexes
    can abort the process. Check inputs before each run.
  * Malformed queries or unequal paired files can lose records. A missing
    -H file can be silently skipped. Check file readability, paired
    counts and the actual SAM header before keeping a result.

Choose a backend

  TAFFISH_CONTAINER_BACKEND=docker taf-minibwa minibwa version
  TAFFISH_CONTAINER_BACKEND=podman taf-minibwa minibwa version
  TAFFISH_CONTAINER_BACKEND=apptainer taf-minibwa minibwa version

Linux amd64 requires SSE4.2 and POPCNT. Linux arm64 uses NEON.
The current directory and normally the home directory are mounted.
Use a new run directory and an account with appropriate permissions.
The image must be available locally for offline use.

Manual  https://github.com/lh3/minibwa/blob/v0.7/minibwa.1
