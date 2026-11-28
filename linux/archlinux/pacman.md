# pacman (package mannager)

# update system.
$ pacman -Syu  
• -S (Sync). This stands for synchronize. It tells pacman to interact with the remote software repositories (servers) rather than local files on your drive.
• -y (Refresh). This downloads a fresh copy of the master package database from the servers so your computer knows what new software versions exist.
• -u (Upgrade). This compares your currently installed software against that newly refreshed database and upgrades any outdated packages.
(Note: Occasionally, you may see pacman -Syyu with two ys. The second y forces a full re-download of the package database even if your system thinks it is already up to date, which is useful if your local database becomes corrupted or you switch download mirrors.)

$ pacman -S package-name  
# queries the sync databases.

$ pacman -Si package-name  
# queries the sync databases, display extensive information.

$ pacman -Ss '^vim-'   
# queries the sync databases.

$ pacman -R package_name  
# remove a single package, leaving all of its dependencies installed.

$ pacman -Rs package_name   
# remove a package and its dependencies which are not required by any other installed package.

$ pacman -Rdd package_name
# To remove a package, which is required by another package, without removing the dependent package.

$ pacman -Qs string1 string2   
# search for already installed packages.

$ pacman -Q   
# list installed packages.

$ pacman -Qe   
# list installed packages - no libs.

$ pacman -Qi   
# list installed packages - more information.

# pacman stores its downloaded packages in /var/cache/pacman/pkg/ and does not remove the old or uninstalled versions automatically, therefore it is necessary to deliberately clean up that folder periodically to prevent such folder to grow indefinitely in size
$ pacman -Sc   
# clean the package cache.

$ pacman -Sw package_name  
# download a package without installing it.

$ pacman -U /path/to/package/package_name-version.pkg.tar.xz   
# Install a 'local' package that is not from a remote repository (e.g. the package is from the AUR).

$ pacman -Sc
# Cleaning the package cache.
$ pacman -Scc
du -sh /var/log

# Options.
-y, --refresh
Download a fresh copy of the master package database from the server(s) defined in pacman.conf(5). This should typically be used each time you use --sysupgrade or -u. Passing two --refresh or -y flags will force a refresh of all package databases, even if they appear to be up-to-date.

# Fix "invalid or corrupted package (PGP signature)" error in Arch Linux
sudo pacman -S archlinux-keyring
# sudo pacman-key --refresh-keys    # Maybe the above command.
