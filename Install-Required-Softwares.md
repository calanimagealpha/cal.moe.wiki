# Install required softwares

You need to install `git`, `Node.js`, `pnpm`, `php`

## Install brew (Mac Only)

run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` in terminal

## Installing git

**Windows**

Visit https://git-scm.com/, click `Download for Windows`, download `64-bit Git for Windows Setup`,  
and run the installer to install `git`

**Mac**

Run `brew install git`

### Verification
To verify the installation, run `git -v`. You should see git version such as `git version 2.38.1.windows.1`.

## Installing Node.js, pnpm

### Install `nvm`, Node version manager

**Windows**

- Visit https://github.com/coreybutler/nvm-windows/releases and download latest `nvm-setup.exe`, and follow the instruction  

- Press `Win + X` and select `Windows Powershell (Admin)`

- Run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`, press `Y`

**Mac**

- Run `brew install nvm`

### Verification
To verify the installation, run `nvm -v`. You should see nvm version number such as `1.1.10`.

### Install Node.js

Run `nvm install lts`, then `nvm use lts`

**Verification**
To verify the installation, run `node -v`. You should see node version number such as `v18.12.1`.

### Install pnpm

Run `npm install -g pnpm`

### Verification
To verify the installation, run `pnpm -v`. You should see pnpm version number such as `7.17.1`.

## Install PHP

### Windows

- Visit https://visualstudio.microsoft.com/downloads/#microsoft-visual-c-redistributable-for-visual-studio-2022,  
download `Microsoft Visual C++ Redistributable for Visual Studio 2022` and install it.
- Visit https://windows.php.net/download and download latest `Thread Safe` Zip file.  
- Unzip downloaded file, place the folder anywhere you want. If unsure, cut and paste the folder in `%localappdata%`.  
  To navigate to `%localappdata%`, enter `%localappdata%` to Windows Explorer address bar like below and press Enter.  
  
<details>
  <summary>Image</summary>

![image](https://user-images.githubusercontent.com/7948651/205456736-091e8554-3ee2-4658-8241-31a8f039f313.png)
</details>  

- Go inside the folder you just pasted and copy the path of the folder. To do so, click the Windows Explorer address bar and copy the path like below  

<details>
  <summary>Image</summary>

![image](https://user-images.githubusercontent.com/7948651/205456803-d54edaa3-d549-4c00-9e87-0729fccea431.png)
</details>

- Press `Win + X`, click `System`, and click `Advanced system settings`  
<details>
  <summary>Image</summary>

![image](https://user-images.githubusercontent.com/7948651/205456982-7d69c770-454c-44e8-aa47-08f7eb84e4ad.png)
</details>

- Click `Environment Variables...`, select the environment variable `Path` under `User variables` and click `Edit`  
<details>
  <summary>Image</summary>

![image](https://user-images.githubusercontent.com/7948651/205457062-3dcca79b-7ae4-406d-9260-e24b51ae5db1.png)
</details>

- Click `New` and copy paste the path of php folder like below  
<details>
  <summary>Image</summary>

![image](https://user-images.githubusercontent.com/7948651/205457272-bafc5bda-d26e-459d-91a0-1d13423f1d22.png)
</details>

- Click `OK` three times to close windows you opened

### Mac

Run `brew install php`


### Verification
**Windows**  
To verify the installation, press `Win + X` and select `Windows Powershell (Admin)` to open new console window.  
Then, run `php -v`. You should see PHP version info like below

**Mac**  
Run `php -v`

```
PHP 8.1.13 (cli) (built: Nov 22 2022 15:49:14) (ZTS Visual C++ 2019 x64)
Copyright (c) The PHP Group
Zend Engine v4.1.13, Copyright (c) Zend Technologies
```