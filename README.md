# NTFS-3G Deduplication Plugin — Extended Recovery

## What's this fork all about?

This fork was born out of necessity, not as a theoretical
exercise or a synthetic proof of concept.

During a real-world migration of a Windows NTFS deduplicated
volume under Linux, 112 files representing over 106 GiB of
logical data could not be successfully transferred using
the existing plugin.

Rather than abandoning the migration, the underlying
deduplication metadata and stream reconstruction logic
were investigated, extended and tested against actual data.

The result: **99.988% recovery coverage by bytes within
the previously unreadable dataset.**

## What has changed?

- Extended support for deduplication reparse format 0x0103.
- Parsing of nested FeRp, RbRp and DdRp structures.
- Multi-segment data reconstruction.
- Segment-aware file offset resolution.
- Improved stream mapping and page boundary handling.
- Support for large-file reads crossing the 4 GiB boundary.
- Improved handling of malformed metadata and incomplete reads.

## Real-world field validation

Validation performed on December 29, 2026.

| Metric | Result |
|---|---:|
| Previously unreadable files | 112 |
| Previously unreadable data | 106.499 GiB |
| Migrated files (size confirmed) | 98 |
| Migrated data (size confirmed) | 106.486 GiB |
| Remaining files | 14 |
| Remaining data | 13.25 MiB |
| Recovery coverage by bytes | **99.988%** |
| Recovery coverage by file count | **87.500%** |

### Independent integrity verification

| Metric | Result |
|---|---:|
| ISO copies in the baseline dataset | 25 |
| ISO copies matching external checksums | 17 |
| Independently checksum-verified data | **51.300 GiB** |
| Publisher-reference matches | 4 |
| Checksum mismatches | **0** |
| Missing reference checksums | 8 |

The checksum-verified dataset includes Microsoft Windows,
Windows Server, VMware ESXi, Proxmox VE, Fedora, Xubuntu,
Android-x86, OmniOS and recovery environments.

Both SHA-256 and SHA-1 reference checksums were used,
depending on their availability.

See the [field validation report](docs/field-validation/20261229/public/README.md)
for detailed statistics, methodology and evidence.

## Engineering and regression testing

The implementation was tested with AddressSanitizer (ASan)
and UndefinedBehaviorSanitizer (UBSan).

Test coverage includes:

- Single-segment and multi-segment metadata.
- Segment boundary transitions.
- Large-file offsets exceeding 4 GiB.
- Stream mapping and page boundaries.
- Partial final pages and EOF.
- Malformed metadata.
- Simulated I/O failures.

Full sequential reads were also performed against actual
deduplicated files, including a Windows Server 2022 ISO
exceeding 4 GiB.

## Known limitations

All remaining files were identified as Microsoft Edge databases and logs,
search indexes, shader caches or web cache files. No ISO images,
virtual machine files, user documents or archives remained within
the migration scope.

Fourteen files remain unresolved and require further
investigation.

The reported recovery coverage is specific to the tested
dataset and is not a universal recovery guarantee.

Successful migration was established through source removal
and matching destination file sizes. Independent content
integrity verification was performed on the ISO subset.

Not all external reference checksums originate directly
from software publishers.

## Project goals

- Improve NTFS deduplication interoperability under Linux.
- Extend support for real-world deduplication metadata.
- Recover data without requiring a running Windows Server
  installation.
- Develop reproducible regression tests.
- Contribute improvements back to the upstream project.

## Upstream and acknowledgements

This project builds upon the work of the original
ntfs-3g-dedup-plugin authors and contributors.

Upstream repository:
https://github.com/smx-smx/ntfs-3g-dedup-plugin

The original project documentation is preserved below.

---

# ntfs-3g-dedup-plugin

Data deduplication is a feature which has been made available on Windows
Server 2012. This splits the files into chunks and identical chunks from
different files are only stored once, thus avoiding storage redundancy.

Details on data deduplication are available on :
https://technet.microsoft.com/en-us/library/hh831602(v=ws.11).aspx

This archive contains the source code for reading deduplicated files
through ntfs-3g. Only reading is supported, and creating deduplicated files
is not on the agenda, and unlikely to be done in the future.

It has been implemented as a plugin to be used from ntfs-3g, thus retaining
the original organization in Windows. Its loading is delayed until some
deduplicated file is accessed. The minimum version of ntfs-3g which can
use the plugin is 2016.2.22AR.1

## Installation

For compiling from source, apply the standard procedure :
```shell
./configure
make
# as root :
make install
```

The archive also contains the binary plugins for Linux and OpenIndiana
for X86 CPUs in 32-bit and 64-bit modes, and for Linux ARM CPU in 32-bit
mode. They have to be moved to a system directory which depends on the
distribution policy and is defined when ntfs-3g is built. Usually this
is :

| Path                                            | OS                     |
|-------------------------------------------------|------------------------|
|/usr/lib/ntfs-3g/ntfs-plugin-80000013.so         | Linux 32-bit       |
|/usr/lib64/ntfs-3g/ntfs-plugin-80000013.so       | Linux 64-bit       |
|/usr/lib/ntfs-3g/ntfs-plugin-80000013.so         | OpenIndiana 32-bit |
|/usr/lib/amd64/ntfs-3g/ntfs-plugin-80000013.so   | OpenIndiana 64-bit |


A simple way to determine the plugin directory is to query where libntfs-3g
is loaded from by running the command (examples below) :
```shell
ldd $(which ntfs-3g)
```

Another way to determine the directory, is to run the command :
```shell
strings $(which ntfs-3g) | grep ntfs-plugin
```
This will return the pattern used by ntfs-3g to load the plugin. If you
get something like "/usr/lib64/ntfs-3g/ntfs-plugin-%08lx.so" then the
plugin must be renamed as "/usr/lib64/ntfs-3g/ntfs-plugin-80000013.so".

Either way, if the directory is not present, you have to create it.

Example 1 :

```shell
$ ldd $(which ntfs-3g)
        linux-vdso.so.1 (0x00007ffc83dd9000)
        libdl.so.2 => /lib64/libdl.so.2 (0x00007fdfb9486000)
        libpthread.so.0 => /lib64/libpthread.so.0 (0x00007fdfb9269000)
        libntfs-3g.so.872 => /lib64/libntfs-3g.so.872 (0x00007fdfb901c000)
        libc.so.6 => /lib64/libc.so.6 (0x00007fdfb8c5b000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fdfb96af000)
```

In this case, the fourth output line shows libntfs-3g is loaded from :
```
        /lib64/libntfs-3g.so.872
```
so ntfs-plugin-80000013.so must be copied to the directory /lib64/ntfs-3g :
```
        /lib64/ntfs-3g/ntfs-plugin-80000013.so
```


Example 2 :

```shell
$ ldd $(which ntfs-3g)
        linux-vdso.so.1 (0x7efad000)
        /usr/lib/arm-linux-gnueabihf/libarmmem.so (0x76ee3000)
        libpthread.so.0 => /lib/arm-linux-gnueabihf/libpthread.so.0 (0x76eb4000)
        libntfs-3g.so.861 => /lib/arm-linux-gnueabihf/libntfs-3g.so.861 (0x76e68000)
        libc.so.6 => /lib/arm-linux-gnueabihf/libc.so.6 (0x76d2b000)
        /lib/ld-linux-armhf.so.3 (0x54b53000)
```

In this case the fourth output line shows libntfs-3g is loaded from :
```
        /lib/arm-linux-gnueabihf/libntfs-3g.so.861
```
so ntfs-plugin-80000013.so must be copied to /lib/arm-linux-gnueabihf/ntfs-3g :
```
        /lib/arm-linux-gnueabihf/ntfs-3g/ntfs-plugin-80000013.so
```

The plugin should be made executable (permissions 0555) and owned by
`root:root` on Linux (or `root:bin` on OpenIndiana).

## Debugging

For debugging (e.g viewing debug messages), you can follow the following procedure

```shell
# build the library
$ make 
# link the plugin to the build dir
# (ntfs-3g only loads plugins from its installation prefix)
$ sudo mkdir /usr/lib/x86_64-linux-gnu/ntfs-3g/
$ sudo ln -sf $PWD/.libs/ntfs-plugin-80000013.so /usr/lib/x86_64-linux-gnu/ntfs-3g/ntfs-plugin-80000013.so
# mount the volume in foreground+ro mode
$ sudo mkdir /mnt/ntfs
$ sudo ntfs-3g -o no_detach,ro,allow_other,plugin=ntfs-plugin-80000013.so /dev/sdXX /mnt/ntfs
```

The plugin will be loaded as soon as a duplicate file is accessed (or a directory that contains one).

You should then see the following log message:

```
Deduplication plugin 1.2.5 for ntfs-3g
```