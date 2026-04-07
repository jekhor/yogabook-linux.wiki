If you want to use this repository in your Ubuntu installation on your Lenovo Yogabook, simply add to apt as shown below. After that you only need to install the required packages and your done. Now every Yogabook support package is installed.

After you are done, follow the rest of the [Quickstart](https://github.com/jekhor/yogabook-linux?tab=readme-ov-file#quick-start) instructions. You can directly start with step 10.

## Setup the repository

To setup the repository you first need to add the gpg key to your database, after that you add the repo. Please check below to find the command needed for your Ubuntu release.

### 26.04 LTS (Resolute Raccon)

```
sudo curl https://packages.ulbricht.casa/api/packages/linux-yogabook/debian/repository.key -o /etc/apt/keyrings/forgejo-linux-yogabook.asc
echo "deb [signed-by=/etc/apt/keyrings/forgejo-linux-yogabook.asc] https://packages.ulbricht.casa/api/packages/linux-yogabook/debian resolute main" | sudo tee -a /etc/apt/sources.list.d/forgejo.list
sudo apt update
```

### 25.10 (Questing Quokka)

```
sudo curl https://packages.ulbricht.casa/api/packages/linux-yogabook/debian/repository.key -o /etc/apt/keyrings/forgejo-linux-yogabook.asc
echo "deb [signed-by=/etc/apt/keyrings/forgejo-linux-yogabook.asc] https://packages.ulbricht.casa/api/packages/linux-yogabook/debian questing main" | sudo tee -a /etc/apt/sources.list.d/forgejo.list
sudo apt update
```

### 24.04 LTS (Noble Numbat)

```
sudo curl https://packages.ulbricht.casa/api/packages/linux-yogabook/debian/repository.key -o /etc/apt/keyrings/forgejo-linux-yogabook.asc
echo "deb [signed-by=/etc/apt/keyrings/forgejo-linux-yogabook.asc] https://packages.ulbricht.casa/api/packages/linux-yogabook/debian noble main" | sudo tee -a /etc/apt/sources.list.d/forgejo.list
sudo apt update
```

## Install required packages

To install the required packages just run the following command, this will install the `alsa` configuration files, the Halo Keyboard driver, a patched Linux kernel and the support scripts to enable auto turn off of the keyboard on rotate.

```
sudo apt install linux-image-yogabook linux-headers-yogabook yogabook-support touch-keyboard alsa-ucm-conf-yogabook
```

After that follow the instructions on the offical [Quickstart](https://github.com/jekhor/yogabook-linux?tab=readme-ov-file#quick-start) of yogabook-linux to continue the installation.

## Thanks and more

A huge thanks goes out to [Yauhen Kharuzhy](https://github.com/jekhor) he provides [the code](https://github.com/jekhor/yogabook-linux) for the packages.

If you are interested in the original the build scripts and pipelines, you can find them [here](https://gitlab.imanuel.dev/packages/yogabook/building/apt-build).