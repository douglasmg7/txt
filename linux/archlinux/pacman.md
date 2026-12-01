# pacman (package mannager)

### Update system.
pacman -Syu  

-S (Sync). This stands for synchronize. It tells pacman to interact with the remote software repositories (servers) rather than local files on your drive.
-y (Refresh). This downloads a fresh copy of the master package database from the servers so your computer knows what new software versions exist.
-u (Upgrade). This compares your currently installed software against that newly refreshed database and upgrades any outdated packages.
(Note: Occasionally, you may see pacman -Syyu with two ys. The second y forces a full re-download of the package database even if your system thinks it is already up to date, which is useful if your local database becomes corrupted or you switch download mirrors.)

### Queries the sync databases.
pacman -S package-name  

### Queries the sync databases, display extensive information.
pacman -Si package-name  

### Queries the sync databases.
pacman -Ss '^vim-'   

### Remove a single package, leaving all of its dependencies installed.
pacman -R package_name  

### Remove a package and its dependencies which are not required by any other installed package.
pacman -Rs package_name   

### To remove a package, which is required by another package, without removing the dependent package.
pacman -Rdd package_name

### Search for already installed packages.
pacman -Qs string1 string2   

### List installed packages.
pacman -Q   

### List installed packages - no libs.
pacman -Qe   

### List installed packages - more information.
pacman -Qi   

### Search for packages that own the specified file(s).
pacman -o ssh
pacman -owns ssh

### pacman stores its downloaded packages in /var/cache/pacman/pkg/ and does not remove the old or uninstalled versions automatically, therefore it is necessary to deliberately clean up that folder periodically to prevent such folder to grow indefinitely in size
### clean the package cache.
pacman -Sc   

### download a package without installing it.
pacman -Sw package_name  

### Install a 'local' package that is not from a remote repository (e.g. the package is from the AUR).
pacman -U /path/to/package/package_name-version.pkg.tar.xz   

pacman -Sc

### Cleaning the package cache.
pacman -Scc
du -sh /var/log

### Options.
-y, --refresh
Download a fresh copy of the master package database from the server(s) defined in pacman.conf(5). This should typically be used each time you use --sysupgrade or -u. Passing two --refresh or -y flags will force a refresh of all package databases, even if they appear to be up-to-date.

### Fix "invalid or corrupted package (PGP signature)" error in Arch Linux

### sudo pacman-key --refresh-keys    # Maybe the above command.
pacman -S archlinux-keyring
