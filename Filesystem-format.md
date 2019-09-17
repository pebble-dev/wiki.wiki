# What's inside PBFS?

PBFS is the RebbleOS implementation of the Pebble filesystem (i.e., the
filesystem that a Pebble watch uses).  Even if we don't maintain on-disk
compatibility with most of PebbleOS's databases, we need to at least be able
to coexist with the PebbleOS filesystem, because the PRF (Pebble Recovery
Firmware) image interacts with the filesystem to read the Bluetooth pairing
database.  (Conversely, it's possible to crash PRF with a bad filesystem
image!  This means that, even if you don't damage the PRF or bootloader
images, it's still possible to brick a Pebble by corrupting the filesystem.)

## Implementations

There are three implementations of PBFS that we know of.

### expbfs / lspbfs

Two tools that Joshua wrote at some point that run on a Linux machine.  `pbfsck` is [here](https://gist.github.com/jwise/18798275df57813d08a23dc7828ab7ce).
These were the predecessors for...

### rcore/fs.c

The RebbleOS implementation of the filesystem.  The RebbleOS implementation
operates in `page`s and `file`s, with `struct page_hdr` and `struct
file_hdr` to lead off each; each page has a `struct page_hdr` at the start,
and specially marked pages are also the beginning of files.  From a page
perspective, files are just streams of bytes that are linked together; a
`file_hdr` is at the beginning of each stream, and contains information
about the filename.

### Pebble firmware, and `qemu_spi_cooker`

This is, presumably, the gold standard filesystem implementation.  Little
about it would be known, except for one odd tool...
`SDKs/4.3/sdk-core/pebble/emery/qemu/qemu_spi_cooker`.  `qemu_spi_cooker` is
an x86_64 Linux binary that seems to format a blank SPI flash image.
Luckily, to our benefit, not only is it unstripped, it also has full DWARF
symbols!

The Pebble implementation has a somewhat more strict division between page
routines and file routines.  They call page routines `ftl_*`, and on top of
those are implemented the `pfs_*` semantic file routines.

## On-disk format

The on-disk format has two layers: pages, and files.

### Logical page numbering ("ftl")

Regions of flash for the filesystem, as it turns out, need not be contiguous
in PebbleOS; page numbers get first mapped into a logical page address
scheme.  On all known Pebbles, filesystem pages do appear to be contiguous,
however.

### Pages and files ("pfs")

The page header is a structure that looks like the following:

* `uint16_t version` -- always `0x5001` on Pebble
* `uint8_t last_written`
* `uint8_t page_flags` -- inverted bitmask
  * 1: valid
  * 2: dead
  * 4: start of stream
  * 8: continuation of stream
* `uint8_t reserved[4]`
* `uint32_t erase_count`
* `uint8_t reserved[9]`
* `uint8_t next_page_crc`
* `uint16_t next_page`
* `uint32_t header_crc`

#### Mounting a filesystem

When you mount a filesystem, you should take the following steps:

* Clean up any files that are out of date.  A file is out of date in any of the following cases; if you run into one of these cases, delete the stream.
  * A file was being deleted (valid && dead && start of stream), but the delete didn't complete (file_hdr->st_delete_complete != 0).
  * A file was being created, but the create didn't complete (file_hdr->st_create_complete != 0).
  * A file is a temporary file (file_hdr->st_tmp_file != 0).
* Find the last written page.
  * Read all pages on flash until `last_written` == `0xfe`.
* Do garbage collection recovery, if needed (if a file named `GC` exists).
* Cautiously scan the entire filesystem looking for a contiguously free erase block to use for GC duties.  Make sure not to write to it for non-GC purposes.

#### Formatting a filesystem

To format a PBFS, do the following:

* Erase the whole filesystem region.
* For each page, write a version number (`page_hdr->version = 0x5001`), the erased flag (`page_hdr->last_written = 0xFE`), and an erase count, if available (or `1`, if not available).

#### Garbage collection

Garbage collection is a part of the PBFS that allows for erase block compaction (i.e., erasing pages within an erase block that have been deleted, but which have not been erased yet, when there may exist pages that are still allocated elsewhere within that page).  When preparing to compact, we create a file called `GC`, which has a data structure at the beginning:

* `uint8_t version`
* `uint8_t flags` -- inverse bitfield (0 is set)
  * 1: GC file is complete, data should be recovered
* `uint16_t gc_start_page` -- page that defines the erase sector that is being compacted
* `uint32_t page_mask`
* `uint8_t num_entries`

A `GC` file then contains up to `SECTOR_SIZE / PAGE_SIZE` pages following; which ones are contained within is as noted in the `page_mask` bitfield, though that is not ultimately used in the recovery process.  The pages are as follows, whether or not they are listed in `page_mask`.

* A 28-byte page header.  This is written directly to the page header for the `i`th page.
* A 4-byte size, `size` (usually either 0 or `PAGE_SIZE - 28`).
* `size` bytes of data, which are then written following the page header.

To recover from interrupted garbage collection, do the following:

* Erase the sector that we are compacting, and write a new header to it.
* For each of the `SECTOR_SIZE / PAGE_SIZE` pages in the file:
  * Read the page header.  Write that to the page.
  * Read a size.
  * Copy that size worth of bytes from the file to the page, immediately following the page header.
* Delete the GC file.

#### Computing a header CRC

* Set `last_written` to 0xFF before computing a checksum
* Apply the `legacy_defective_checksum` to everything but the `header_crc` field.
  * The `legacy_defective_checksum` is that which is implemented by the `stm32_crc` Python module.
* The next_page_crc is a non-inverted crc8 with polynomial 0x2F.  Note that the 16-bit data is processed big-endian (i.e., for 0x0001, the CRC processes first 0x00, then 0x01).
  * Note that both the next_page and next_page_crc are included in the `header_crc`.  This means that it is not possible to extend a file after it has been created.

#### Reserving pages for a version-incompatible filesystem

TBD if it's possible to 'steal' pages from PebbleOS without making it upset.

### Files ("pfs")

#### Computing a file header CRC

* A file header CRC is a `legacy_defective_checksum` computed over everything in 
`compute_file_header_crc`

#### Creating (or replacing) a file

Note that, because next_page is included in the header_crc for a page, the size of a file is defined at its birth.

* To create a file, write its header, including linking through all of its next_pages, with st_create_complete and st_tmp_file set to 0xFFFF in the initial header.
* Once all page headers have been written, clear st_create_complete to 0x00.
* If the file is immediately ready for use (i.e., it is not replacing an existing file), clear st_tmp_file to 0x00.
* If the file is replacing an existing file, leave st_tmp_file at 0xFF until ready to replace the file.  Then, when ready to replace the file, delete the old file and clear st_tmp_file to 0x00.  (Note that this leaves a write hole; if the device is rebooted between delete and clearing st_tmp_file, then the file could be lost.)
  * A RebbleOS extension that would be compatible with PebbleOS would be to start with st_tmp_file at 0xFFFF; then upon completion, clear it to a page number that defines the file that it's overwriting; then erase that page's file; then set to 0 after erasing is complete.  This should make the whole operation fully transactional on RebbleOS, with no degradation of behavior on PebbleOS.