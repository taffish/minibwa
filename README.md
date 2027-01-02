# Minibwa

Minibwa indexes a FASTA reference and maps short or accurate long reads from FASTA or FASTQ files to produce SAM or PAF alignments.

Minibwa is developed by the [Minibwa project](https://github.com/lh3/minibwa/releases/tag/v0.7). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `minibwa` · `0.7-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/minibwa/0.7-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/minibwa) and [GHCR](https://github.com/taffish/minibwa/pkgs/container/minibwa).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Minibwa 0.7 reports `0.7-r421` and provides `minibwa` with indexing and alignment subcommands. Its `mem` mode silently ignores some options, and a successful exit can leave partial indexes or truncated output. Use fresh filenames and check the resulting files.

## Installation

[Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare Docker, Podman or Apptainer. This package was tested with TAFFISH 0.13.0. Linux amd64 requires SSE4.2 and POPCNT; Linux arm64 uses NEON. See [tested combinations](#technical-details).

Install this release for your account.

```sh
taf update
taf install minibwa 0.7-r1
```

The runtime needs `ghcr.io/taffish/minibwa:0.7-r1` or a SIF made from that image. Stage the image before working offline. Minibwa itself needs no service, account, database download or cache. No references or example reads are included.

## Quick Start

Work in a fresh writable directory with space for the index and results. Supply a readable FASTA reference (`in.fa`) and FASTA reads (`q.fa`). TAFFISH normally mounts the current directory and home at their host paths. Place the files there or supply an explicit backend bind. Keep originals read-only where practical.

**Use a new prefix (`db`) and a new output (`fresh.sam`).** Never write to inputs, links to them or valuable results. A partial index or a truncated output can accompany exit status 0. Check stderr and the files after each step.

**Use simple paths and trusted words.** Core 0.13.0 assembles command-mode words as shell text. Passing a prefix such as `"token pair"` can write files under `token`. The outer shell normally removes those quotes. Keep paths free of spaces and shell metacharacters, or preserve inner quoting and verify the generated line with `taf-minibwa-v0.7-r1 --compile minibwa version` adapted to the exact command. Never rely on quoting to make untrusted command text safe.

```sh
taf-minibwa-v0.7-r1 minibwa index -t1 in.fa db
```

Check that both `db.l2b` and `db.mbw` were created and are nonempty. If either is missing or incomplete, stop, rebuild the whole set under a fresh prefix and use that prefix in the remaining steps. Read back the stored sequences as FASTA on stdout:

```sh
taf-minibwa-v0.7-r1 minibwa getref db.l2b
```

Check the sequences against your reference. Confirm `q.fa` is readable before mapping. **A missing query can leave only a SAM header or truncate PAF output to zero bytes, even with exit status 0.**

```sh
taf-minibwa-v0.7-r1 minibwa map -o fresh.sam db q.fa
```

Inspect `fresh.sam`. Check the header, query names and expected record counts; a header alone is not enough.

## Usage

### Indexing and mapping

Without an explicit index prefix, Minibwa uses the reference filename, including any suffix. Pass the common prefix to `map`, not a member filename. Without `-o`, mapping writes to stdout. Logs and diagnostics use stderr. Use `map -f` for PAF.

### Help and versions

The command after `taf-minibwa-v0.7-r1` selects the executable. Keep `minibwa` before each subcommand, including `version`. The wrapper handles `--help`, `--version` and `--compile`. A leading `--` ends wrapper option handling but still allows command selection. The native top-level `--version` is an unknown command. Native `map --version` also reports the program version.

```sh
taf-minibwa-v0.7-r1 --help
taf-minibwa-v0.7-r1 --version
taf-minibwa-v0.7-r1 minibwa version
taf-minibwa-v0.7-r1 -- --help
taf-minibwa-v0.7-r1 minibwa map --help
```

The launcher reports `0.7-r1`; the native program reports `0.7-r421` (upstream revision 421). The last two commands show the native command list and mapping options.

See the [terminal guide](docs/help.md) and the [versioned manual](https://github.com/lh3/minibwa/blob/v0.7/minibwa.1). Look up `minibwa` on [TAFFISH Hub](https://taffish.github.io/en/apps/minibwa/0.7-r1/).

## Inputs and Outputs

The reference is FASTA; queries may be FASTA or FASTQ. Inputs may be gzip compressed. See the [upstream limitations](https://github.com/lh3/minibwa/blob/v0.7/README.md#limitations) for input scope.

| Operation | Input and result | Scope |
| --- | --- | --- |
| `index` | FASTA to `.l2b` and `.mbw`, plus `.meth.mbw` with `--meth` | Default, explicit prefix, stdin with explicit prefix, `-l`, `--meth` and their combination |
| `map` | Prefix plus queries to SAM or PAF | Single file, paired files, interleaved input, gzip, stdin, named output, headers, `-f`, `--chain-only`, `--mmap`, `--hic` and `--meth` |
| `mem` | Prefix plus queries to SAM | Partial legacy argument compatibility. Does not install BWA or guarantee BWA output |
| `fa2bit`, `genbwt` | FASTA to long-2bit, then BWT with sampled suffix array | Individual indexing stages |
| `genraw`, `raw2bwt`, `gensa` | PAC, raw BWT, recoded BWT and sampled suffix array | Separate low-memory stages, including the raw-input form of `gensa` |
| `getref`, `fastmap`, `bench` | Long-2bit to FASTA, seeding diagnostics, timing and checksum | Diagnostic tools. Keep file outputs distinct |
| `version`, `--help` | Version or command list | Use the native forms above |

### Protect previous results

These behaviors were reproduced with the original executable and with the launcher on disposable files. They are preserved to keep the native interface intact.

* **Status alone is unreliable.** A missing subcommand argument, unknown mapping option or bad preset can report usage or an error and still return 0. An unknown indexing option can be ignored while files are written. Missing references or absent or corrupt indexes can terminate the process abnormally. Validate arguments and files, inspect stderr and verify the expected output independently.
* **Index writes are separate.** A blocked member can leave a partial index with status 0. Low-memory indexing also uses intermediate contents at the final paths. A regular rebuild may leave an older `.meth.mbw` untouched. Use a new prefix every time. `index --meth` writes `.l2b`, `.mbw` and `.meth.mbw` under one prefix. Ordinary `map` reads `.l2b` and `.mbw`. `map --meth` reads `.l2b` and `.meth.mbw`. After a failure, rebuild the whole set under a fresh prefix and check it by reading it back.
* **Named output opens early.** After loading the index, `map` and `mem` open the `-o` file before opening queries. If a query file is missing, default SAM output can leave only the header in an existing file. PAF output from `map -f` can truncate it to 0 bytes. Both can exit 0. A missing output directory can instead yield status 0 with no file and no specific error.
* **Keep output paths separate.** Naming an input as output can destroy that input, even through a symlink or hard link. Use a new, writable path separate from inputs, indexes, aliases and valuable results. Shell redirection also truncates files before the command runs.
* **Check input and output counts.** Malformed FASTQ or different counts in paired files can skip records with a warning. A missing `-H` header file can be silently ignored. Check readability and format first, inspect warnings, compare the expected query names and verify any requested header lines.
* **Check option semantics.** Legacy `mem` ignores several options, including `-A`, `-p` and `-M`. Prefer native `map` options. In v0.7, `options.c` sets the adaptive flag even for `-x sr`. Specify `--adap=no` to disable it explicitly.

## Technical Details

This package exposes the Minibwa v0.7 command-line program. C library development examples, alternate allocators and build-time feature switches are outside its runtime interface. For a local checkout, use `taf install --from .` from the package root.

<details>
<summary>Tested platforms and backend checks</summary>

| Native Linux platform | Tested backends |
| --- | --- |
| amd64, SSE4.2 and POPCNT | Docker, Podman and Apptainer with a read-only SIF |
| arm64, NEON | Docker and Podman |

Set `TAFFISH_CONTAINER_BACKEND` to `docker`, `podman` or `apptainer` to select a backend. See [the terminal guide](docs/help.md). Each tested combination ran the manifest commands in fresh offline environments and the real wrapper against writable host files. Docker and Podman also ran the same probes without root privileges or DAC overrides on a read-only root. The tests cover software behavior on synthetic format fixtures. They make no claim about scientific accuracy, performance or every optional setting. Equivalent scoring and debug variations were not separately validated.

</details>

<details>
<summary>Source and build</summary>

The [release source archive](https://github.com/lh3/minibwa/releases/download/v0.7/minibwa-0.7.tar.bz2) corresponds to [commit d6d9f87d](https://github.com/lh3/minibwa/commit/d6d9f87d300908622306382cbe17d5ffd2879d2f). Its SHA-256 is `ea5f974a03fbd5f5dd3c7d4323d6e63917c440d26767bf649d008cebb96c7701`. The [Dockerfile](docker/Dockerfile) uses unmodified upstream code, GCC and the default Makefile with OpenMP, mimalloc and low-memory indexing. The runtime includes the executable, system libraries, notices, build recipe and corresponding source. The compiler remains in the build stage.

</details>

## License and Citation

TAFFISH packaging uses [Apache-2.0](LICENSE). The [upstream project](https://github.com/lh3/minibwa/blob/v0.7/LICENSE.txt) uses MIT with component-specific grants. The default executable includes [bwtgen.c](https://github.com/lh3/minibwa/blob/v0.7/bwtgen.c) under GPL-2.0-or-later and libsais under Apache-2.0. The combined program is conveyed under [GNU GPL version 3](https://opensource.org/license/gpl-3.0) using the later-version option. See the [Apache compatibility statement](https://www.apache.org/licenses/GPL-compatibility.html) and [component credits](docker/NOTICE), including QSufSort, mimalloc, kseq and ksort.

The image itself contains the corresponding source at `/usr/local/share/doc/minibwa/source.tar.gz`, alongside the Dockerfile, notices and license texts. The archive contains the unchanged build inputs without the external test fixtures. Keep the source, recipe and notices with redistributed copies.

<details>
<summary>Extract the corresponding source</summary>

After installation, work in a new directory. Shell redirection truncates an existing `source.tar.gz` before the command runs.

```sh
taf-minibwa-v0.7-r1 cat /usr/local/share/doc/minibwa/source.tar.gz > source.tar.gz
```

Verify the archive before extracting it:

```sh
tar -xzf source.tar.gz
```

In `minibwa-0.7`, run `make` with the dependencies listed in [NOTICE](docker/NOTICE).

</details>

Cite Li H and Homer N. [Fast genomic read alignment with minibwa](https://doi.org/10.1093/bioinformatics/btag856). *Bioinformatics* (2026). [PMID 43076048](https://pubmed.ncbi.nlm.nih.gov/43076048/).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
