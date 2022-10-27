Welcome to the hexpmg wiki!

## commands

type `-i` install a program `-R` to remove a program or `-h` to list all of the commands.


## how it works

hexpmg runs the pkg file that is associated with the program you want to install. the pkg file has the instructions to install/configure the program.


## how to make a pkg file

if you simply want to git clone a project and move the program to /bin you have to write `pkginstall='exe'` under dependencies=""
and in the pkgconfig() function put `if [ "$pkginstall" == "exe" ]; then
		chmod +x ~/$pkgname/$pkgname && sudo mv ~/$pkgname/$pkgname /bin 
	fi` btw make sure you call the function at the end of the file and that the name of the package is the same as the folder.
also to see more on how to make a pkg file go to the pkg files in my github and copy off of those

## pkmgr
if you want to install a program from a package manager such as cargo make sure you add these three things to the pkg file `dependencies="cargo"` `pkginstall="pkgmgr"` `pkmgr="cargo"` then add this inside of the pkgconfig() function `if command -v $pkmgr >/dev/null; then
		$pkmgr install $pkgname
	else
	    sudo apt install $pkmgr && $pkmgr install $pkgname
	fi`
