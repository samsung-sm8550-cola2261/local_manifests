# local_manifests
## How to setup and build Android ROM
- ### Ubuntu:
### 1. Get ```repo``` tool:
```bash
sudo apt update
```
```bash
sudo apt install git repo
```

### 2. Get dependencies to build Android ROM:
```bash
sudo apt update
```
```bash
sudo apt install -y bc bison build-essential ccache curl flex g++-multilib gcc-multilib git git-lfs gnupg gperf imagemagick lib32ncurses-dev lib32readline-dev lib32z1-dev libelf-dev liblz4-tool libncurses6 libncurses-dev libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc zip zlib1g-dev python3 python-is-python3 libncurses6 python3-pip unzip vim openjdk-17-jdk repo
```
### 3. Choose where to place Android ROM source with ```cd``` command
- Setting up android source requires at least 300 GB of disk space

### 4. Pull and initialize ROM manifest:
```bash
repo init -u [rom manifest] -b [branch] --git-lfs
```
For example let's setup LineageOS 24.0
```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
```
If you are low on disk space, you can use ```--depth=1``` flag
```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1
```
- It saves around 50-100 GB
- Always use ```--no-clone-bundle``` when using ```repo sync``` to prevent pulling full clone bundles

### 5. Download device manifest:
Device manifest is useful to setup device trees to build.

Put your manifests here:
```bash
cp ~/manifest.xml .repo/local_manifests
```

### 6. Sync (Download) android source:
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```
- ```-c``` tells ```repo``` to only sync selected branches (decreases load)
- ```-j$(nproc --all)``` tells ```repo``` how many threads to use when syncing. ```$(nproc --all)``` returns total available CPU threads
- ```--force-sync``` tells ```repo``` to fix issues without user confirmation
- ```--no-clone-bundle``` tells ```repo``` to not use clone bundles
- ```--no-tags``` tells ```repo``` to not fetch tags

### 7. Start the build:
Prepare the environment
```bash
source build/envsetup.sh
```
Prepare build system to build for device
```bash
breakfast [device]
```
Begin building
```bash
brunch [device]
```
