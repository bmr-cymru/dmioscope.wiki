# Compatibility

The `dmioscope` tool has been tested on Red Hat Enterprise Linux 6.8, and 7.2 (and later updates), as well as Fedora 23, and 24, but should work on any current Linux distribution that includes the `dmstats` command (`LVM2-2.02.127` / `device-mapper-1.02.104` or later).

The command uses the `Python` interpreter and is currently compatible with versions `2.6` or later of `Python 2`. Support for `Python 3` runtimes will be added in a later release.

# Downloading `dmioscope`
To download the script, either clone or download the git repository using the steps given on the [dmioscope home page](https://github.com/bmy-cymru/dmioscope), or perform the following steps to download only the executable file:

## Downloading the executable script

1. Run the following commands in the directory where you would like to place the script (for e.g. `/bin`, `/root/bin`, or some other directory in the local file system):

```
$ wget -O dmioscope https://raw.githubusercontent.com/bmr-cymru/dmioscope/master/dmioscope.py
$ chmod +x dmioscope
```

The account used must have write permissions for the directory.

2. If the directory used in step one is part of the `PATH` the command can be run simply as `dmioscope`:

```
# dmioscope -b8 vg00/lvol0
```

If the directory is not part of `PATH` then the path to the script must be given:

```
# ./dmioscope -b8 vg00/lvol0
```

Or:

```
# /path/to/dmioscope -b8 vg00/lvol0
```

The script requires root privileges or `sudo` access in order to communicate with the kernel `device-mapper` driver.
