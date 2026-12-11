# pwned-pw-download


## TL;DR

Download the pwned password database, and look up passwords or SHA-1 hashes of passwords in your local database.


### TL;DR 0. Clone code

Fetch the code:

```sh
git clone [https://github.com/lcn2/pwned-pw-download.git](https://github.com/lcn2/pwned-pw-download.git)
cd pwned-pw-download
```


### TL;DR 1. Install code

```sh
sudo make install
```


### TL;DR 2. Form top of the pwned password tree

Create the top-level directory for the pwned password tree:

```sh
sudo mkdir -p /usr/local/share/pwned.pw.tree
sudo chmod 0755 /usr/local/share/pwned.pw.tree
```


### TL;DR 3. Download the pwned password database

Download the pwned password database:

```sh
sudo pwned-pw-download -v 3 /usr/local/share/pwned.pw.tree
```


### TL;DR 4. Resume if interrupted while downloading

If your download is interrupted and you want to continue from where it left off:

```sh
sudo pwned-pw-download -v 3 -c /usr/local/share/pwned.pw.tree
```


## What is pwned?

A good definition of *pwned* is found at:

> <https://en.wikipedia.org/wiki/Leet#Owned_and_pwned>

*pwned* is a slang form of *owned*: to appropriate or to conquer to gain ownership.

For information as to why a pwned password should **NOT** be used, see:

* <https://haveibeenpwned.com/Passwords>
* <https://haveibeenpwned.com/FAQs>


## Why not use the API?

The `pwned-pw-download` tool downloads the pwned password tree onto your computer.
Once you complete the download, **NO NETWORK ACCESS IS REQUIRED** to check if
a password has been pwned:

* There is **NO** network API required.
* There is **NO** messy .NET stuff.
* There is **NO** delay while a network request is being serviced.
* There is **NO** network service outage to worry about.
* There is **NO** risk that your pwned lookup will be visible over the Internet.
* Checking if a password (or its SHA-1 hash) is in the local pwned password tree is quick.
* Checking if a password (or its SHA-1 hash) has been pwned is completely private to your machine.

BTW: We have nothing against the other pwned tools you might find.
We just prefer using a local tool that can be inspected and/or adapted as needed.


## To fetch this repo onto your machine

```sh
git clone [https://github.com/lcn2/pwned-pw-download.git](https://github.com/lcn2/pwned-pw-download.git)
```


## The pwned password tree

The pwned password tree contains 4,369 directories, 1,048,576 data
files, and 4,096 `curl.out` diagnostic files.  The size of the 4-level
pwned password tree, compressed, is about 40.0 GiB.

The uncompressed pwned password tree is about 73.8 GiB,
which is why we recommend against using `-b` to disable
compression if you can help it.

Using the following commands, you can determine the number of unique
pwned passwords, total instances of pwnage, and average pwnes per password:

```sh
cd /usr/local/share/pwned.pw.tree
find . -name '*.bz2' | xargs bzcat | sed -e 's/^.*://' |
  awk '{count += $1;} END {print "pwned:", count, "passwords:", NR, "average:", count/NR;}'
```

As of 2026 Dec 11: The pwned password tree contained 2,069,122,357
unique pwned passwords, and 57,005,678,400 instances of password pwnage,
for an average of about 27.56 pwnes per password.

FYI: On 2026 Jul 02: The pwned password tree contained 2,068,408,781
unique pwned passwords, and 57,002,655,265 instances of password pwnage,
for an average of about 27.56 pwnes per password.

As you can see, the pwned password tree does grow over time, although
the number of newly pwned passwords increases only slowly.  Updating your
downloaded tree every year or two is likely sufficient for many
purposes.


## Why a 4-level tree?

The `pwned-pw-download` shell script downloads the entire dataset used by
[HIBP](https://haveibeenpwned.com/Passwords) into a 4-level directory tree.

Unlike flat downloads, this avoids creating a single huge directory with
over a million files, which is inefficient on many filesystems.  Instead, it
builds a 4-level tree where each bottom-level directory contains only 256
data files, plus a `curl.out` file for diagnostic purposes.


## The pwned-pw-download tool

The `pwned-pw-download` tool downloads the pwned password database
into a compressed 4-level tree.

As of 2026 Dec 11: `pwned-pw-download` takes about 51 minutes
to download and compress the tree on the fly (your time
may vary depending on network and host speeds):

```sh
sudo time /usr/local/bin/pwned-pw-download -v 3 /usr/local/share/pwned.pw.tree
```

which produced:

```text
...
pwned-pw-download: debug[1]: processing: 00
pwned-pw-download: debug[3]: processing: 000
pwned-pw-download: debug[3]: processing: 001
...
pwned-pw-download: debug[3]: processing: FFE
pwned-pw-download: debug[3]: processing: FFF

real    50m49.404s
user    78m35.480s
sys     16m30.835s
```

**IMPORTANT NOTE**: As of 2026 Dec 11, the original files from
<https://api.pwnedpasswords.com/range>
are in "_DOS_" (`CRLF`) format and lack a final newline character.
The `pwned-pw-download` tool assumes you prefer standard UNIX line endings
and converts the files using the `dos2unix(1)` utility.  Should you
prefer the original file format, pass both `-d -a` on the command line.


## The ispwned tool

Given a pwned password database installed in a 4-level tree, `ispwned`
determines whether passwords (or the SHA-1 hashes of passwords)
are known to have been pwned.

The check runs locally on your machine using common UNIX/Linux utilities.
`ispwned` is a readable shell script that can be inspected
and/or modified as needed—there is no opaque binary to wonder about.


## To install

```sh
sudo make install
```

**NOTE**: You do **NOT** have to install the tools.  Running `make install` places
`pwned-pw-download` and `ispwned` into `/usr/local/bin`
if you have privileges to write to `/usr/local/bin`.

To install them elsewhere, such as `/var/tmp`:

```sh
make install DESTDIR=/var/tmp
```

Or you can run the commands directly from within the `pwned-pw-download` repository
without installing anything:

```sh
cd pwned-pw-download
./pwned-pw-download ...
./ispwned ...
```


## Example of using pwned-pw-download

Create the pwned password tree directory:

```sh
sudo mkdir -p /usr/local/share/pwned.pw.tree
```

To download the database, we suggest:

```sh
sudo pwned-pw-download -v 3 /usr/local/share/pwned.pw.tree
```

If your download is interrupted and you want to continue:

```sh
sudo pwned-pw-download -v 3 -c /usr/local/share/pwned.pw.tree
```

**NOTE**: The commands above assume that `pwned-pw-download` is in
your `$PATH`.  If it is not, supply the full path
to the `pwned-pw-download` tool.

If you make the pwned password tree read-only:

```sh
sudo chmod -R ogu-w -v /usr/local/share/pwned.pw.tree
```

and later wish to reload or update the pwned password database, you will
need to make the directories in the pwned password tree writable before rerunning:

```sh
find /usr/local/share/pwned.pw.tree -type d | sudo xargs chmod +w -v
```

**NOTE**: You do not have to use `/usr/local/share/pwned.pw.tree`;
that path is simply the default convention.


## Example of using ispwned

The examples below assume that the pwned password database has been downloaded
under the default `/usr/local/share/pwned.pw.tree` directory.  If you
placed it elsewhere, add `-d /path/to/tree` to the commands.

**NOTE**: The examples below assume that `ispwned` is in
your `$PATH`.  If it is not, supply the full path
to the `ispwned` tool.

Supply a password as an argument:

```sh
ispwned password
```

If you prefer **NOT** to pass the password as a command-line argument (where
someone running `ps(1)` might be able to see it), run `ispwned` without
any arguments, type one password per line on standard input, and finish with EOF (`Ctrl-D`):

```sh
ispwned
```

Check the SHA-1 hash of a password instead:

```sh
ispwned -s 5BAA61E4C9B93F3F0682250B6CF8331B7EE68FD8
```

You can supply multiple passwords on the command line:

```sh
ispwned password passw0rd Passwd
```

On 2026 Dec 11, this produced:

```text
ispwned: Notice: password: password has been pwned 52373976 times
ispwned: Notice: password: passw0rd has been pwned 1612620 times
ispwned: Notice: password: Passwd has been pwned 8986 times
```

You can supply multiple SHA-1 hashes on the command line:

```sh
ispwned -s 5BAA61E4C9B93F3F0682250B6CF8331B7EE68FD8 7C6A61C68EF8B9B6B061B28C348BC1ED7921CB53 9FD1BD6CBC8FDC427A5A59FC996049732E029440
```

On 2026 Dec 11, this produced:

```text
ispwned: Notice: SHA-1 hash: 5BAA61E4C9B93F3F0682250B6CF8331B7EE68FD8 found with count: 52373976
ispwned: Notice: SHA-1 hash: 7C6A61C68EF8B9B6B061B28C348BC1ED7921CB53 found with count: 1612620
ispwned: Notice: SHA-1 hash: 9FD1BD6CBC8FDC427A5A59FC996049732E029440 found with count: 8986
```

If you have a file of passwords, one per line:

```sh
ispwned < pw.list
```

If you have a file of SHA-1 hashes of passwords, one per line:

```sh
ispwned -s < sha1.pw.list
```

To suppress all standard output other than critical errors, use `-q`:

```sh
ispwned -q < check.list
```

To have `ispwned` also report when a password is **NOT** found in the
local pwned password tree, use the `-o` option:

```sh
ispwned -o dfasdfds2f sadfdsfsdafsdafasd fbwebwefiewbfwe
```

On 2026 Dec 11, this produced:

```text
ispwned: Notice: no evidence found that password: dfasdfds2f has been pwned
ispwned: Notice: no evidence found that password: sadfdsfsdafsdafasd has been pwned
ispwned: Notice: no evidence found that password: fbwebwefiewbfwe has been pwned
```

`ispwned` exits `0` if none of the passwords (or SHA-1 hashes
if `-s` is given) are found in the local pwned password tree.
If any password (or SHA-1 hash if `-s` is given) is found, it
exits `1`:

```sh
if ispwned -q < pw.list ; then
    echo "no pwned passwords detected"
else
    echo "something was pwned"
fi
```

To print only the pwned count and password/hash (printing `0` when not pwned):

```sh
ispwned -o -c ...
```

To print the total number of not-yet-pwned, pwned, and total passwords/hashes on `stderr`:

```sh
ispwned -t -q < pw.list.txt
74 9926 10000
```

In the example above, 99.26% of the passwords in `pw.list.txt` were found to be pwned.


## ispwned usage

```text
usage: ispwned [-h] [-v level] [-V] [-d topdir] [-b bzip2] [-g grep] [-S sha1sum]
               [-s] [-q] [-o] [-O] [-c] [-t] [-B] [arg ...]

    -h          print help message and exit
    -v level    set verbosity level (def level: 0)
    -V          print version string and exit

    -d topdir   pwned password tree is under topdir (def: /usr/local/share/pwned.pw.tree)
    -b bzip2    path to bzip2 tool (def: /usr/bin/bzip2)
    -g grep     path to grep tool (def: /usr/local/bin/grep)
    -S sha1sum  path to sha1sum or shasum tool (def: /opt/homebrew/var/homebrew/linked/coreutils/libexec/gnubin/sha1sum)

    -s          args are SHA-1 hashes (def: args are passwords)
    -q          stay quiet about pwned passwords/hashes (def: announce pwned passwords/hashes on stdout)
    -o          also print non-pwned passwords/hashes on stdout (def: stay quiet about non-pwned passwords/hashes)
    -O          print ONLY non-pwned passwords/hashes on stdout (def: announce pwned, stay quiet about non-pwned)
                    NOTE: -o and -O conflict

    -c          print only pwned count and password/hash (def: do not)
                    NOTE: if -o and not pwned, print count as 0 - only way a 0 pwned count is printed under -c
                    NOTE: if pwned count is <= 0, or is an invalid count, print pwned count as -1
                    NOTE: -q and -c conflict
    -t          print the total number of not-yet-pwned, pwned, total passwords/hashes on stderr (def: do not)
    -B          print brief notices, skip name and Notice tag: (def: do output name and notice tag)

    [arg ...]   args are passwords, or SHA-1 hashes if -s (def: read from stdin)

Exit codes:
     0         no evidence that a password (or hash if -s) has been pwned
     1         at least 1 password (or hash if -s) was found to be pwned
     2         -h and help string printed or -V and version string printed
     3         command line error
     4         topdir not found, or is not searchable, or some file under topdir was not found, or is not readable
     5         grep tool not found, or is not executable
     6         bzip2 tool not found, or is not executable
     7         sha1sum tool not found, or is not executable, or sha1sum tool exited non-zero
     8         line read or arg was empty (0 length), or hash was not a valid SHA-1 hash
 >= 10         internal error

ispwned version: 1.3.0 2026-12-11
```


## pwned-pw-download usage

```text
usage: pwned-pw-download [-h] [-v level] [-V] [-a] [-d] [-p parallel] [-U BASE_RANGE_URL] [-b] [-c] topdir

    -h          print help message and exit
    -v level    set verbosity level (def level: 0)
    -V          print version string and exit

    -a          do NOT append a final newline to downloaded files (def: do)
    -d          do NOT un-DOS downloaded files (def: convert using /opt/homebrew/bin/dos2unix)
    -p parallel curl(1) files up to parallel at a time (def: 64)
    -U base_url curl(1) files from under base_url (def: [https://api.pwnedpasswords.com/range](https://api.pwnedpasswords.com/range))
    -b          do NOT bzip2 downloaded files (def: use /usr/bin/bzip2 on downloaded files)
    -c          continue downloading, assume existing data is current (def: download from the beginning, overwrite any data)

    topdir      top of the 4-level pwned password tree to form

    Try: mkdir -p pwned.pw.tree ; pwned-pw-download -v 3 pwned.pw.tree

    NOTE: A common location to place the tree is: /usr/local/share/pwned.pw.tree
    NOTE: For more information, see: [https://github.com/lcn2/pwned-pw-download#pwned-pw-download](https://github.com/lcn2/pwned-pw-download#pwned-pw-download)

Exit codes:
     0         all OK
     2         -h and help string printed or -V and version string printed
     3         command line error
     4         bash version is too old
     5         cannot make some directory under topdir
     6         some curl command exited non-zero
     7         some dos2unix command exited non-zero, or dos2unix command not found
     8         some bzip2 command exited non-zero, or bzip2 command not found
 >= 10         internal error

pwned-pw-download version: 1.5.0 2026-12-11
```


## pwned password tree layout

The pwned password tree has 4 levels.  By default, files are of the form:

```text
i/j/k/ijkxy.bz2
```

where `i`, `j`, `k`, `x`, `y` are UPPER CASE hex digits:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

If you used `-b` to disable `bzip2(1)` compression, files will be of the form:

```text
i/j/k/ijkxy
```

Each line of a data file is of the form:

```text
35-UPPER-CASE-HEX-digits, followed by a colon (":"), followed by an integer
```

For example, all pwned passwords with a SHA-1 hash beginning with `12345` will be found in:

```text
1/2/3/12345.bz2
```

(or `1/2/3/12345` if `-b` was used).

**NOTE**: The first 3 single SHA-1 hex characters are duplicated in the 3 directory levels.


## Example: a line from 1/2/3/12345.bz2

The `1/2/3/12345.bz2` file, when uncompressed, contains the following line:

```text
00772720168B19640759677862AD5350374:20
```

The full SHA-1 hash of the pwned password is the 5 hex digits from the filename,
plus the 35 hex digits on the line before the colon (`:`):

```text
1234500772720168B19640759677862AD5350374
```

The `20` after the colon (`:`) means that the given password has been pwned at
least 20 times and should **NOT** be used.


## Example: Lookup password in the tree

Consider the password:

```text
password
```

The SHA-1 hash of "`password`" is:

```text
5BAA61E4C9B93F3F0682250B6CF8331B7EE68FD8
```

Using the first 5 hex digits, inspect the file:

```text
5/B/A/5BAA6.bz2
```

Look for the remaining 35 hex digits followed by a `:`:

```sh
bzgrep -F 1E4C9B93F3F0682250B6CF8331B7EE68FD8: 5/B/A/5BAA6.bz2
```

or if `-b` was used:

```sh
grep -F 1E4C9B93F3F0682250B6CF8331B7EE68FD8: 5/B/A/5BAA6
```

On 2026 Dec 11, this produced the line:

```text
1E4C9B93F3F0682250B6CF8331B7EE68FD8:52373976
```

This indicates that the password "`password`" has been pwned at least 52,373,976 times!


## Integer pwned counts

The integer count (following the remaining 35 hex digits and `:`) is
normally `> 0`.  In theory, however, any integer value might be found, so one should not
special-case any integer value that is `<= 0`.

A `0` count could be a way that a password is declared pwned when
the number of instances found is unknown.  Moreover, counts `<= 0`
could be the result of an integer overflow on the part of the
creators of the pwned password dataset.

Therefore, the count should be regarded as informational, and is **NOT**
a means to determine whether a given password is pwned.


## Reporting Security Issues

To report a security issue, please visit "[Reporting Security Issues](https://github.com/lcn2/pwned-pw-download/security/policy)".
