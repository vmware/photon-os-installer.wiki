The kickstart file defines a Photon image. It can be used in an ISO installation, or "offline" to build Photon images from scratch.

The kickstart file follows the `yaml` syntax, and can be written in `json` (which is a subset of `yaml`).

These are the options:

## `additional_files` (optional)

Contains list of maps from source files (or directories) to destination files
(or directories) } to copy to the target system. Source files
(directories) will be looked up in `search_path` list.

Example:
```yaml
additional_files:
    - resizefs.sh: /usr/local/bin/resizefs.sh
    - resizefs.service: lib/systemd/system/resizefs.service
```

## `additional_packages`

Same as `packages`

## `additional_rpms_path` (optional)

Provide a path containing additional RPMS that are to be bundled into the image.

## `bootmode` (optional)
Sets the boot type to support: EFI, BIOS or both.

  - ***Acceptable values:*** `bios`, `efi`, `dualboot`
  - ***Default value:*** `dualboot` for `x86_64` and `efi` for `aarch64`

- `bios` will add special partition (very first) for first stage grub.
- `efi` will add ESP (Efi Special Partition), format is as FAT and copy
there EFI binaries including grub.efi
- `dualboot` will add two extra partitions for `bios` and `efi` modes.
  - This target will support both modes that can be switched in bios
settings without extra actions in the OS.

Example:
```yaml
    bootmode: bios
```

## `disk`

Deprecated, use `disks`.

## `disks`

- Target disks to install into. Contains a map of disk ids,
exactly one of them has to be `default`. These can contain either devices
such as `/dev/sda`, or filenames with sizes. Sizes are in MB units. The disk ids can
be referred to in the `partitions` section, or the `default` will be used.

Note that for a live (ISO) installation, you need to set a `device`'. Using
`filename` is only useful when creating images (for example to create
OVA images).

Examples:
```yaml
disks:
    default:
        device: /dev/sda
```

With a device path:
```yaml
disks:
    default:
        device: /dev/disk/by-path/pci-0000:03:00.0-scsi-0:0:1:0
```
Using a disk image:
```yaml
disks:
    default:
        filename: rootdisk.img
        size: 2048
```
Multiple disks:
```yaml
disks:
    default:
        filename: rootdisk.img
        size: 2048
    bigdisk
        filename: bigdisk.img
        size: 100000
```

## `eject_cdrom` (optional)
- Eject or not cdrom after installation completed.
  - **Boolean:** _true_ or _false_
  - **Default value:** true

Example:
```yaml
eject_cdrom: false
```

## `hostname` (optional)
- Set target host name.
  - **Default value:** "photon-_randomized-string_"

Example:
```yaml
hostname: photon-machine
```