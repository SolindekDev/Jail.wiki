# How to download
There is no way to download **Jail** yet, but you can [build the project from the source](#building-from-source).
# Building from source
You can build **Jail** from GoLang source code.
## Install required dependencies
To build the project from the source, you’ve got to have `GoLang` and `Git` installed. 
### Linux
#### Ubuntu (and other Debian-based distributions)
```
sudo apt-get install golang-go git
```
#### Arch 
```
sudo pacman -S go git
```
### macOS
```
brew install golang-migrate git
```
### Windows 
- [GoLang](https://go.dev/dl/)
- [Git](https://git-scm.com/download/win)

## Build
### Linux && macOS
```
git clone https://github.com/SolindekDev/Jail
cd Jail/Source/go
./fast_build.sh
```
### Windows
```
git clone https://github.com/SolindekDev/Jail
cd Jail/Source/go
./fast_build.bat
```
or you can build the newer version of **Jail**, but you need to download [vlang](https://vlang.io)

```
git clone https://github.com/SolindekDev/Jail
cd Jail/Source/v
./fast_build.bat
```

