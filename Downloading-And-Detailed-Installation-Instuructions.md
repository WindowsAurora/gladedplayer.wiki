# 1. Prerequisites

Before you can install gladedplayer, you need to ensure that the following libraries and dependencies are installed on your Linux system.

## 1.1 Installing Required Libraries

To install these libraries, you'll need to use your system's package manager. Here are the commands for commonly used package managers:

- **Debian/Ubuntu:**
  ```shell
  sudo apt-get install tmux mplayer python3
  ```

- **Red Hat/CentOS:**
  ```shell
  sudo yum install tmux mplayer python3
  ```

- **Arch Linux:**
  ```shell
  sudo pacman -S tmux mplayer python
  ```

- **Fedora:**
  ```shell
  sudo dnf install tmux mplayer python3
  ```

- **openSUSE:**
  ```shell
  sudo zypper install tmux mplayer python3
  ```

## 1.2 Checking for Installed Dependencies

You can verify if the required libraries are installed by running the following commands:

- To check for `tmux`:
  ```shell
  tmux -V
  ```

- To check for `mplayer`:
  ```shell
  mplayer -version
  ```

- To check for `python3`:
  ```shell
  python3 --version
  ```

If these commands display version information, it means the dependencies are installed.

---

# 2. Downloading and Installing gladedplayer

Now that you have the required dependencies, let's proceed with downloading and installing the gladedplayer.

## 2.1 Downloading the gladedplayer

1. Open a terminal window.

2. Navigate to the directory where you want to download gladedplayer. For example, to download it to your home directory:

   ```shell
   cd ~
   ```

3. Download the latest release from GitHub.

   ```shell
   wget https://github.com/WindowsAurora/gladedplayer/releases/latest/download/v0.1.0.tar.gz
   ```

4. Extract the downloaded archive:

   ```shell
   tar -zxvf v0.1.0.tar.gz
   ```

Congratulations! You have successfully downloaded and installed gladedplayer on your Linux system. You can now use gladedplayer as per your requirements.
please refer to gladedplayer documentation for usage instructions.