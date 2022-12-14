Welcome to the hexpmg wiki!

## hexpmg is not a replacement 
hexpmg is not a replacement for your distros package manager. hexpmg is only used for downloading and compiling programs from source so you don't have to. note hexpmg wont have every program in it's repos so hexpmg is NOT a replacement.


## commands

`-i` install a program `-R` to remove a program or `-h` to list all of the commands.
new commands: `-RAP` Remove All Pkgs this does NOT remove the programs that you installed with hexpmg. RAP removes all the -pkg files that are used to install the programs you want. you should run this command after you install a program because they are made to be used once after you install a program. so if you don't want a ton of pkg files sitting in your home Directory run `-RAP`. and if you want to update a program just run `hexpmg -Up` "name of program".


## how it works

hexpmg runs the pkg file that is associated with the program you want to install. the pkg file has the instructions to install/configure the program.

## Bugs
you may encounter an error when reinstalling or updating a program like this fatal: destination path 'name of program' already exists and is not an empty directory. this is not really a problem. to fix this just remove the folder that was installed with the program and it should work. oh and don't forget to run hexpmg -RAP first.


## how to make a pkg file

if you simply want to git clone a project and move the program to /bin you have to write `pkginstall='exe'` under dependencies=""
and in the pkgconfig() function put `if [[ "$pkginstall" == "exe" ]]; then
		chmod +x ~/$pkgname/$pkgname && sudo mv ~/$pkgname/$pkgname /bin 
	fi` btw make sure you call the function at the end of the file and that the name of the package is the same as the folder.
also to see more on how to make a pkg file go to the pkg files in my github and copy off of those

## pkmgr
if you want to install a program from a package manager such as cargo make sure you add these three things to the pkg file `dependencies="cargo"` `pkginstall="pkgmgr"` `pkmgr="cargo"` then add this inside of the pkgconfig() function `if command -v $pkmgr >/dev/null; then
		$pkmgr install $pkgname
	else
	    sudo apt install $pkmgr && $pkmgr install $pkgname
	fi`

## hexpmg repo
so you made your pkg file now where do you put it? well you have come to the right place, at the moment i don't really have a way for people to upload their pkg files to the repo but if you want to see what is inside it here is the link `https://github.com/hexisXz/hexpmg-repo` i will update this soon.


## hexpmg-repo.latest 
hexpmg-repo.latest is the hexpmg repo with the latest pkg files. things could break so i would recommend using the normal hexpmg repo but pkg's will be held back a week or two to make sure everything works fine.