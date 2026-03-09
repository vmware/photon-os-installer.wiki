The kickstart file defines a Photon image. It can be used in an ISO installation, or "offline" to build Photon images from scratch.

The kickstart file follows the `yaml` syntax and can be written in `json` (which is a subset of `yaml`).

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

Same as `packages`, see below.

## `additional_rpms_path` (optional)

Provide a path containing additional RPMS that are to be bundled into the image.

## `ansible`

A list of configurations to run ansible scripts on the image.
Example:
```yaml
ansible:
    - playbook: /usr/share/ansible/stig-hardening/playbook.yml
      logfile: ansible-stig.log
      verbosity: 2
      extra-vars: "@/usr/share/ansible/stig-hardening/vars-chroot.yml"
      skip-tags:
          - PHTN-50-000245
```

## `bootmode` (optional)
Sets the boot type to support: EFI, BIOS or both.

  - ***Acceptable values:*** `bios`, `efi`, `dualboot`
  - ***Default value:*** `dualboot` for `x86_64` and `efi` for `aarch64`

- `bios` will add a special partition (very first) for first stage grub.
- `efi` will add ESP (Efi Special Partition), format is as FAT and copy
their EFI binaries including grub.efi
- `dualboot` will add two extra partitions for `bios` and `efi` modes.
  - This target will support both modes that can be switched in bios
settings without extra actions in the OS.

Example:
```yaml
    bootmode: bios
```

## `build_mounts`

Directories that will be bind mounted into the target filesystem just after all other filesystems are mounted, and unmounted just before all other filesystems are unmounted again. The mounted directories will only be available during build time.
This is to allow accessing additional files from the host without copying them.
Configuration:

```
build_mounts:
    source_dir: /dest_dir
```

For example:

```
build_mounts:
    extras: /tmp/extras
```

The source directory is relative to the host (or in case of the build container, the container running the installer). The destination directory is relative to the target filesystem.
If the target directory does not exist, it will be created. However, it will not be removed after unmounting and, therefore, may linger as an empty directory. Therefore, unless that is acceptable, it is recommended to use a subdirectory of `/tmp` that will not persist or reuse a directory that is expected to exist but empty (like `/mnt/cdrom`).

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

## `docker` (optional)
Allows installation of docker images. Contain a dictionary with one item `images`, which contains a list of configurations. Each configuration item contains a dict with the required field `method`, which can be set to either `pull` or `load`. If the method is `load`, the configuration requires another field `filename` containing an absolute path or a relative path from the current working directory to a docker image that was created using `docker save`. If the method is `pull`, the configuration requires another field `image` containing a docker image name that will be pulled using `docker pull` from a docker registry.

Example:
```
docker:
    images:
        - method: pull
          name: photon:5.0
        - method: load
          filename: photon-installer.tar
```

Additional options for each image:

- `tags` is a list of tags to be added to the image
- `drop-tags` (boolean) will remove the original name tag of the image. Note that if `True`, at least one tag needs to be set with `tags` or the image will be removed.

## `eject_cdrom` (optional)
- Eject or not cdrom after installation is completed.
  - **Boolean:** _true_ or _false_
  - **Default value:** true

Example:
```yaml
eject_cdrom: False
```

## `environment` (optional)
Set environment variables with a dictionary that will be available in scripts. Example:
```
environment:
  CUSTOM_VAR1: "value1"
  CUSTOM_VAR2: "value2"
  BUILD_NUMBER: "12345"
  DEPLOYMENT_ENV: "production"
  INSTALL_SOURCE: "automated"
```

## `firstboot` (optional)
Add scripts that will run on first boot, that is the first time the built appliance will power on.

POI creates a marker file `/etc/firstboot.to_be_run`, and a `systemd` service with a condition on that file's existence.
On first boot, the service starts, and runs scripts in `/etc/firstboot.d/` via `ExecStart`. When scripts have been run, the marker file will be deleted via `ExecStartPost`. On any subsequent boot, the service will not be started because the marker file does not exist anymore.

Configuration:
In the ks file, scripts can be added as a list under scripts under firstboot, like:

```
firstboot:
    scripts:
        - firstboot-test.sh
```

Scripts must be executable and have the extension .sh.

## `grub` (optional)
Grub configuration, for user and password for grub:

Example:
```
grub:
    user: admin
    password_pbkdf2: grub.pbkdf2.sha512.10000. ...
```
The password hash must be generated with `grub2-mkpasswd-pbkdf2`, a plain text password is not allowed in the ks file.

By default, the password hash will be set to `grub.pbkdf2.sha512.10000.REPLACEWITHHASH` which is impossible to generate with any password. So the password will have to be set by logging in as root and replacing the password in the `grub.cfg` file.

## `hostname` (optional)
- Set target host name.
  - **Default value:** "photon-_randomized-string_"

Example:
```yaml
hostname: photon-machine
```

## `linux_flavor` (optional)
Sets the package name used for the kernel.
```yaml
linux_flavor: linux
```

## `linux_flavor_<arch>` (optional)
Sets the package name used for the kernel, specific for an architecture. This takes precedence over `linux_flavor` for the given architecture.
```yaml
linux_flavor_aarch64: linux
```

## `live` (optional)
- Should be set to false if target system will not be run on
 host machine. When it set to false, installer will not add EFI boot
 entries, and will not generate unique machine-id.
  - **Boolean:** _false_ if "disk" is /dev/loop and _true_ otherwise.

Example:
 ```yaml
live: False
```

## `log_level` (optional)
- Set installer logging level.
  - **Acceptable values:** _"error"_, _"warning"_, _"info"_, _"debug"_
  - **Default value:** _"info"_

```yaml
log_level: debug
```

## `manifest_file` (optional)
Name of the manifest file. The installer will create a manifest file containing the configuration file used, the list of packages installed (including their versions), the partitions created and other information. The file will be compressed and copied to `/var/log/poi` inside the final image.

## `no_unmount` (default: `False`, optional)
If set to `True`, directories will not be unmounted when finished. Used for debugging purposes. It is recommended to use:
```yaml
no_unmount: --param unmount=False
```
and run the installer with `--param=True` to set this flag, to avoid saving (and maybe delivering) a config file with the option set.

## `ostree` (optional)
- Atomic flavor of Photon OS.
- Define the type of repo data used for installing the OS
- There are two types:
  1. Default Repo(comes with ISO)
  2. Custom Repo (Remote server)
  - _"default_repo":_ (required)
    - **Boolean:** _true_ or _false_
      - _true_ : Default Repo is selected
      - _false_: Custom Repo is selected
    - **Default value:** _true_

Example:
```yaml
ostree:
    default_repo: True

```
  - `repo_url` (Required, Only If Custom Repo is selected)
    - **Supported Values:** Valid "repo" URL of remote server where repo data exists
  - `repo_ref` (Required, Only If Custom Repo is selected)
    - **Supported Value:** Valid "ref" path which was mentioned for
                           creation of Base Tree on remote server

Example:
```yaml
ostree
    default_repo: False,
    repo_url: http://<ip>:<port>/repo
    repo_ref: photon/4.0/x86_64/minimal
```

## `packagelist_file`
Contains file name which has a list of packages to install. See also `packagelist_files` below.

Example:
```yaml
packagelist_file: packages_minimal.json
```

## `packagelist_files`
Similar to `packagelist_file`, but can set a list of multiple package list files.

Example:
```yaml
packagelist_files:
  - packages_minimal.json
  - packages_stig.json
```

A package list file is a file in json format, containing a dictionary with the key `packages`, with a list of packages. Example:
```json
{
    "packages": [
        "acl",
        "bc",
        "bridge-utils",
        ...
    ]
}
```
Architecture specific packages can be specified with `packages_<arch>`, for example:
```json
...
    "packages_x86_64": ["linux"]
}
```
Other keys can be present but will be ignored.

## `packages`
Contains list of packages to install. Similar to specifying file(s) with a list of packages with `packagelist_files`, but inline.

Example:
```yaml
packages
  - minimal
  - linux
  - initramfs
```

## `partition_type` (optional)
- Set partition table type. Supported values are: "gpt", "msdos".
 - **Default value:** _"gpt"_

Example:
```yaml
partition_type: msdos
```

## `partitions` (optional)
- Contains a list of partitions to create.
- Each partition is a dictionary of the following items:
 - `filesystem` (optional)
  - Filesystem type.
      - **Supported values:** `swap`, `ext4`, `vfat`, `xfs`, `btrfs`.
    If not set `ext4` will be used.
  - `disk_id` (_optional_)
    If not set, the `default` from `disks` (see above) will be used.
  - `mountpoint` (required for non "swap" partitions)
    - Mount point for the partition.
  - `size`:
    - Exactly one of `size` or `sizepercent` (see below) is required.
    - Size of the partition in MB. If 0 then partition is considered
  as expansible to fill rest of the disk. Only one expansible
  partition is allowed.
  - `sizepercent`:
    - Size of the partition in percent of the total disk space.
    - Only one of `size` and `sizepercent` can be set per partition.
  - `ab`:
    A boolean (default: `False`). When set, a "shadow" partition will be created.
    This feature enables the system to create a shadow partition (snapshot of user-defined partition) of a user defined partition.
    This is required to support the system upgrade/rollback functionality via AB System Upgrade mechanism.
    Note that the space set is per individual partition. So if the size is for example set to 128 MB, a total of 256 MB will be used.

Examples:

```yaml
partitions:
    - mountpoint: /
      size: 0
      filesystem: ext4
    - mountpoint: /boot
      size: 128
      filesystem: ext4
    - mountpoint: /root
      sizepercent: 5
      filesystem: ext4
    - sizepercent: 5
      filesystem: swap
```

- `mkfs_options`: (optional)
  - Additional parameters for the `mkfs` command as a string
- `fs_options`: (optional)
  - fs options to be passed to the mount command as a string

Example:
```yaml
fs_options: nodev,noexec,nosuid
```

- `btrfs`: (optional)
  - Creates `btrfs` volumes and subvolumes.
  - Value is a dictionary with 1 required and 1 optional key.
  - `label`: (optional)
    - Name of the parent volume label.
  - `subvols` (optional)
    - Subvolumes inside parent volume.

Example:
```yaml
        disk_id: default
        partitions:
            mountpoint: /
            size: 0
            filesystem: btrfs
```
Example to create subvols:
```yaml
    partitions:
        mountpoint: /
        size: 2048
        filesystem: btrfs
        btrfs:
            label: main
            subvols:
                - name: rootfs
                  mountpoint: /root
                - name: home
                  mountpoint: /home
                  subvols:
                      - name: dir
                        mountpoint: dir1
```
 - `lvm`: (optional)
    - Will logical volume (LVM) for this partition.
    - Value is a dictionary with 2 required keys:
    - _`vg_name` (required)
      - Name of a virtual group to put the current partition into.
      - Several partitions may have the same "vg_name"
    - `lv_name` (required)
      - Unique logical volume name of the partition.

Example, also showing partitions on multiple disks:
```yaml
partitions:
    - mountpoint: /boot
      size: 128
      filesystem: ext4
    - mountpoint: /
      size: 0
      filesystem: ext4
      lvm:
          vg_name: vg_root_0
          lv_name: lv_root_0
    - size: 0
      filesystem: swap
      disk_id: swap
    - mountpoint: /rpms
      size: 0
      lvm:
          vg_name: vg_rpm_0
          lv_name: lv_rpm_0
      disk_id: rpms
      fs_options:
          - noauto
```

## `network`: (optional)
Used to configure the network.

- The syntax roughly follows the cloud-init or netplan configuration, but not all options are supported.

 - `version`: Set to "2". If set to "1" the legacy config will be used, see below.

 - `hostname`: set the hostname.

 - `ethernets` Settings for ethernet interfaces. Each interface has an 'id',
    which can be any name that may be referenced for example for VLANs. It can
    be the interface name.

    - Within any `id`:

      - `match` : set a way to match this interface. Can be 'name' or 'macaddress'.

      - `dhcp4` : boolean, set to true or false

      - `dhcp6` : boolean, set to true or false

      - `accept-ra` : boolean, set to true or false. Whether to accept
    Router Advertisement for IPv6.

      - `addresses` : a list of ip addresses (IPv4 or IPv6) with cidr netmask.

      - `gateway` : the default gateway.

      - `nameservers` : a dictionary with "addresses" containing a list of name servers,
    and "search" with a list of search domains.

 - `vlans`: Settings for VLAN interfaces. Similar to _"ethernets"_ above,
    but with these additional required settings:

   - `id`: the VLAN id (integer in the range 1..4094)

   - `link` : the id of the ethernet interface to use, from the "ethernets"
    configured. Note that the interface needs a "name" (without wildcards) in its "match".
    For example `"match":"eth0"` is allowed, but `"match":"e*"` is not, or just a macaddress is not allowed.

Example:
```yaml
network:
    version: "2"
    nameservers:
        addresses:
            - 8.8.8.8
            - 8.8.4.4
    ethernets:
        id0:
            match:
                name: eth0
            dhcp4: True
```

Example using DHCP on any physical interface with a name starting with "e" (for example "eth0" or "ens33"):
```yaml
network:
    version: 2
    hostname: photon-machine
    ethernets:
        id0:
            match:
                name: "e*"
            dhcp4: True
```
Example with the first physical interfaces identified by their MAC address, the second by its name and a VLAN interface using the second physical interface:
```yaml
network:
  version: '2'
  hostname: photon-machine
  ethernets:
    id0:
      match:
        macaddress: '11:22:33:44:55:66'
      addresses:
        - 192.168.2.58/24
      gateway: 192.168.2.254
    nameservers:
      addresses:
        - 8.8.8.8
        - 8.8.4.4
      search:
        - vmware.com
        - eng.vmware.com
    id1:
      match:
        name: eth1
      addresses:
        - 192.168.4.58/24
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
        search:
          - vmware.com
          - eng.vmware.com
  vlans:
    vlan0:
      id: 100
      link: id1
      addresses:
        - 192.168.100.58/24
      gateway: 192.168.100.254
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
        search:
          - vmware.com
          - eng.vmware.com
```

## `password` (optional)
- Set root password. It is dictionary of the following items:
  - _"text"_ (required) password plain text (_"crypted"_ : _false_)
  or encrypted (_"crypted"_: _true_)
  - _"crypted"_ (required) Hint on how to interpret "text" content.
  - _"age"_ (optional) Set password expiration date. If not set, then
  used Photon OS default password aging value.
  - **Value:** integer. Meanings:
    - Any positive number - password will be expired in
    so many days from today.
    - Zero (0) - marks password as already expired. root
    will be asked to change current password during the
    first login.
    - Minus one (-1) - removes root password expiration date.
  - **Default value:**
```yaml
password:
    crypted": true,
    text: "*"
```

Example:
```yaml
password:
    crypted: False
    text: changeme
    age: 0
```
## `postinstall` (optional)
Contains a list of lines to be executed as a single script on the target after installation. The commands will run chrooted in the target.

Example:
```yaml
postinstall":
  - #!/bin/sh
  - echo \"Hello World\" > /etc/postinstall
```
## `postinstallscripts` (optional)
Contains list of scripts to execute on the target after installation. Similar as for `postinstall` (see above) the commands will run chrooted in the target.

Scripts will be looked up in `search_path` list.

Example:
```yaml
postinstallscripts:
  - rpi3-custom-patch.sh
```
## `preinstall` (optional)
Contains list of lines to be executed as a single script on the target before installation starts.
The commands will *not* run in a chroot, because at this stage there is no shell yet installed. To access that target file system, use the pre-defined shell variable `POI_ROOT`. For example, to create a directory, do:
```yaml
preinstall:
   - mkdir ${POI_ROOT}/opt
```

Can set shell variables that will can be used in other places.

Example:
```yaml
disk: $DISK
preinstall
  - #!/bin/sh",
  - ondisk=$(ls -lh /dev/disk/by-path/ | grep 'scsi-0:0:1:0' | cut -d' ' -f 9)
  - export DISK="/dev/disk/by-path/$ondisk"
```

## `preinstallscripts` (optional)
This contains list of scripts to execute on the target before installation starts. Execution is similar to `preinstall`, see above.

Scripts will be looked up in `search_path` list.

Example:
```yaml
preinstallscripts
  - find_disk.sh
```

## `public_key` (optional)
A dictionary with keys `reason` and `key`. The `reason` MUST be set, but any string is allowed. This is meant as a reminder - for example, it can be "for debugging", in which case it should be removed for a final product. Or it can be "used by foobar", which may be a legitimate reason to have this key, and is used in the final product.

The `key` is the actual key.

If this is set, root login in `/etc/ssh/sshd_config` will be enabled by setting `PermitRootLogin yes`.

Example:
```
public_key:
    reason: temporary key for debugging, please remove
    key: ssh-ed25519 AAAAxxxxx okurth@somecomputer.bar.com
```

## `repos`
Sets the repositories used for package installation. This is a dictionary with the repo names as keys, containing the repository configurations. The same options as in https://github.com/vmware/tdnf/wiki/Repository-Configuration can be used. The variables `$releasever` and `$basearch` can be used for `baseurl`.

Example:
```yaml
repos:
    photon:
        name: "Photon 4.0"
        baseurl: https://artifactory.eng.vmware.com/artifactory/photonos-rpm-local/$releasever/photon_updates_$releasever_$basearch/
        enabled: 1
        gpgcheck: 0
```

## `search_path` (optional)
List of directories to search for additional files and scripts.

Example:
```yaml
search_path:
  - /home/user
  - /tmp
```

## `security` (optional)
Set SELinux and FIPS settings.

Example:
```
security:
    selinux: permissive
    fips: True
```
`selinux` can be set to `enforcing`, `permissive`, `disabled` or `null`.
`fips` can be set to `False`, `True` or `null`.

If `selinux` is set to any value, the package `selinux-policy` will be installed.
If `selinux` is set to a value other than `null`, `SELINUX` in `/etc/selinux/config` will be set to that value.
If `selinux` is set to `permissive` or `enforcing`, the kernel command line will get the parameters `security=selinux selinux=1`

If `fips` is set to any value, the package `openssl-fips-provider` will be installed.
If `fips` is set to `True`, `fips=1` will be set in the kernel command line.

The kernel command line will be set in `/boot/grub2/grub.cfg`.


See also https://vmware.github.io/photon/docs-v4/administration-guide/support-for-selinux/ and https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/4/html/reference_guide/s2-selinux-files-etc#s3-SELinux-files-etc-sysconfig-selinux .

## `tdnf_cachedir` (optional)
If set, this directory will be used as the cache dir for `tdnf`. This is useful if the cache can be reused for another image build, or the cached packages can be used for other purposes. It may also save using space in the compressed disk image because the packages will never be written to it, which may consume space even if the files are deleted but the unused blocks are not zero'ed.
