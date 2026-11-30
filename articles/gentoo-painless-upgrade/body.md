Gentoo has many advantages and is the ultimate choice for many Linux users.
However, Gentoo is a bit of a pain to upgrade,
especially if it has not been upgraded for a long time and there are many errors that can prevent you from entering the upgrade process.

For example, there are many errors when upgrading the world. The USE changes are recommended to be merged manually into package.use.
perl-related errors can usually be resolved with the perl-cleaner tool.
The remaining dependencies are usually still very difficult to resolve.

<img src="world1.png" style="max-width:100%">

<img src="world2.png" style="max-width:100%">

<img src="world3.png" style="max-width:100%">


My solution is to copy the printed upgrade list into a file and use a script that forces the installation to go in order.
Once this is done, the system will be almost up to date.  
Additionally, try using the emerge upgrade world command again. Even if there are still errors, they will be easier to locate and fix.

<img src="copy-list.png" style="max-width:100%">

The script has only one parameter: the path to the text list file.  
The script content:
```
#!/bin/bash
# Install an emerge -pv list in order with --nodeps; resumable via "$1.done".
set -o pipefail
set -o errexit

input="$1"
done_file="$input.done"
touch "$done_file"

while IFS= read -r line
do
    [ "$line" == "" ] && break
    [[ "$line" =~ ^'['(ebuild|binary) ]] || { echo -e "\n Skip: $line\n\n"; continue; }
    grep -qxF "$line" "$done_file" && continue
    pname="${line#*] }"
    pname="${pname%% *}"
    pname="${pname%%:*}"
    opts=()
    if [[ "$line" =~ ^'[binary' ]]; then
        pname="${pname%-*}"    # strip binpkg build id
    else
        opts=(--usepkg-exclude "$(qatom -F '%{CATEGORY}/%{PN}' "$pname")")
    fi
    echo -e "\n\n$pname\n"
    emerge -v --nodeps --oneshot "${opts[@]}" "=$pname" < /dev/null
    echo "$line" >> "$done_file"
    sleep 1
done < "$input"
```

Sometimes upgrading the world only reports errors and does not print the upgrade list.  
You can try upgrading some software first. Any time that emerge has some errors and there is a printed upgrade list, you can use the script to upgrade.


### Update:

I found that Gentoo upgrade problems can be solved by emerge with the `--nodeps` parameter, which can install programs that have dependency problems and are not allowed to be installed. In turn, we can break the dependency loop and solve various problems including world upgrades.

Sometimes I also like to use `emerge -C` to delete unimportant programs in order to solve problems.

Also, the above script has been modified to use the `--nodeps` parameter instead of ebuild compile, install, etc.
The old version installed each package with the lower-level `ebuild` command (`$pname` is `category/name`, `$pfile` is `name-version.ebuild`):

```
cd /usr/portage/$pname
ebuild $pfile compile
ebuild $pfile install
ebuild $pfile qmerge
rm -rf /var/tmp/portage/*
```

`ebuild` runs the build phases of a single ebuild file directly, bypassing emerge, so dependencies are not checked at all.
`emerge --nodeps` ignores dependencies in the same way, but it is simpler:
there is no need to locate the ebuild file, emerge cleans up the build directory by itself, and it can also install binary packages.


### Update 2:

I found that the reason there are so many errors when preparing to upgrade the system is that the `world` list contains a lot of base libraries.
In fact, the `world` list should only keep the final applications we explicitly want to install.
This way, when upgrading, the dependencies of those applications will be updated to suitable versions automatically.
But if the dependency libraries are also included in the `world` list, the system will try to upgrade them to the latest versions too,
which often leads to conflicts and errors.

We can fix this by directly editing `/var/lib/portage/world` to clean up the list.


### Update 3:

Building everything from source is getting slower and slower,
and my server doesn't have enough RAM and disk space to compile some big packages anymore.
So I switched both my PC and the server to Gentoo's binary package host (binhost), and upgrading is much more comfortable now.

The script above has been updated to support binary packages:
`[binary ...]` lines in the list are installed from the binhost,
while `[ebuild ...]` lines (e.g. packages with custom USE flags) are still built from source.
It also records finished lines in `<list>.done`, so after fixing an error, just run it again to continue.
