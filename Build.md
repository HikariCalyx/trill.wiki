This page covers how to build Trill for other special platforms.

## Last known working Rust toolchain version
1.91.0

## Ubuntu 18.04
You should install Ubuntu 18.04 with the same architecture as target device. For example, if you want to build Trill running on Ubuntu 18.04 for [[Nintendo Switch]], you'll need to install Ubuntu Server 18.04 on an ARM64 target, like Raspberry Pi. 

You can also use UTM on Apple Silicon based Mac computer for better build performance, but only serial port can be used for interacting with OS. Only choose "OpenSSH Server".

### Install Build Dependencies
1. Install required dependencies.
```bash
sudo apt-get install -y libssl-dev libglib2.0-dev pkg-config cmake build-essential libclang-dev libgtk-3-dev clang-6.0 llvm libasound2-dev curl wget git libfuse2
```

2. Install Rust. Choose advanced installation, and change the channel from stable to 1.91.0.
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

3. Clone this repository.
```bash
git clone --recurse-submodules https://github.com/HikariCalyx/trill
cd trill
```

4. Run the build script.
```bash
bash ./linux/build_arm64.sh
# For AMD64 build: bash ./linux/build.sh
```

5. You can use sftp to pull the build result from build machine to your PC.
```bash
# assuming the build machine's IP address is 192.168.245.131
sftp <username>@192.168.245.131
cd trill/dist
get trill*
```