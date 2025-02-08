Download ImDisk

```
curl https://cyfuture.dl.sourceforge.net/project/imdisk-toolkit/20250206/ImDiskTk-x64.zip?viasf=1 -o ImDiskTk-x64.zip
```

Extract ImDisk

```
tar -xf ImDiskTk-x64.zip & del -f ImDiskTk-x64.zip
```

Run installation setup

```
cd ImDiskTk20250206 & install.bat
```

Creating a 2 GB virtual disk mounted on "V:"

```
imdisk -a -s 2G -m V: -p "/fs:ntfs /q /y" -o fix -P
```