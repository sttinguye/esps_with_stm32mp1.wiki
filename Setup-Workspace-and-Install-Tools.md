# 1. Hardware checklist

<ins>Must-have</ins>:
- [ ] **STM32MP157C-DK2** Discovery kit
- [ ] MicroSD card with at least 8Gb of memory
- [ ] Micro USB Type-B to USB Type-A cable
- [ ] Micro USB Type-C to USB Type-A cable
- [ ] **5V-3A** power supply
- [ ] A computer/laptop running **Ubuntu 22.04** (or 20.04).

> [!NOTE]
> we use the **STM32MP157C-DK2 Discovery kit** and a computer running **Ubuntu 22.04** so this document will refer to those devices only. Change commands/codes accordingly if you use other platforms to replicate this work.

> [!IMPORTANT]
> Regarding the **STM32MP157C-DK2 Discovery kit**, make sure it is assembled correctly as described in [STM32MP157C-DK2 - hardware description](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_hardware_description#Board_assembly).

**Reasons why you should use Ubuntu 22.04**: ...to be continued



# 2. Setup real-life Workspace

![Development_setup](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/b3d3edfb-d231-45a0-b377-e0c4a5622dc7)

![STM32MP157x-DKx_HDMI](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/9d4a4ed7-9c3f-4370-9c70-6bd58f850284)

![workspace setup](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4131c919-f0db-4e6c-8633-794e7a77cbe6)



# 3. Setup Workspace on the Ubuntu 22.04 host machine


## 3.1. Host vs Target

Use the Ubuntu 22.04 machine as the host machine, and the STM32MP157C-DK2 as the target.


## 3.2. Open Terminal on the host machine

Open a terminal on the Ubuntu 22.04 host computer.

![Ubuntu terminal](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/080fadf9-b9fb-4fda-a5a3-4eb00bccff9f)

> [!IMPORTANT]
> From now on, the commands in code blocks **without** any prompt (e.g., $) mean that those commands must be executed on the Ubuntu 22.04 host machine.
> 
> For example, this code block shows command `ls` without a prompt. 
> ```
> ls
> ```
> 
> A command with a prompt would look something like this: `$ ls`.
> 
> So you copy the command and paste it into the Ubuntu 22.04 host machine
> 
> ![command ls in terminal](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/33d4dd7a-34d5-4dc9-a3e7-fe561f26ffc6)

> [!TIP]
> Click on the Copy icon of Github's code block to copy the commands, then open a text editor of your choice and paste the commands into it to modify the commands to suit your needs, and finally paste your final commands into the Ubuntu terminal.
> 
> The following example image shows the Copy icon (in red circle).
![Copy icon](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/72f2882e-8a66-430f-8778-b7a877e5bc4b)


## 3.3. Check the host machine Internet access

The command below enables checking for Internet access through http/https protocols
```
wget -q www.google.com && echo "Internet access over HTTP/HTTPS is OK !" || echo "No internet access over HTTP/HTTPS ! You may need to set up a proxy."
```

The above command should return `Internet access over HTTP/HTTPS is OK !`

If it shows otherwise, a proxy for http/https protocols is required. Please find other articles online to resolve this issue if you face it.


## 3.4. Create our Workspace

Create the Workspace directory on the host computer.
```
cd
mkdir STM32MPU_workspace
cd STM32MPU_workspace
```

Type the following commands to create our workspace based on which Ecosystem we are using. Recall that we are using [STM32MPU-Ecosystem-v5.0.0](https://wiki.st.com/stm32mpu/wiki/STM32_MPU_ecosystem_release_note_-_v5.0.0), so we create directory `STM32MPU-Ecosystem-v5.0.0`.
```
mkdir STM32MPU-Ecosystem-v5.0.0
cd STM32MPU-Ecosystem-v5.0.0
```

If you read the [STM32MP157x-DKx - software distributions](https://wiki.st.com/stm32mpu/wiki/STM32MP157x-DKx_-_software_distributions), you will see that ST offers 3 software Packages:
* Starter Package
* Developer Package
* Distribution Package

So we create 3 directories to add more information on which software package we are specifically using.
```
mkdir Starter-Package
mkdir Developer-Package
mkdir Distribution-Package
```

Next, we create our STM32MPU tools directory. This is where we will install our tools to for our workspace.
```
cd ..
mkdir STM32MPU-Tools
cd STM32MPU-Tools
```

Next, create a temporary directory. We use this directory to store downloaded files. Normally, downloaded files are archive files, so we use this directory to uncompress the archive files.
```
cd $HOME/STM32MPU_workspace
mkdir tmp
```

Now we create directory `manual` as a Workspace for our manual build.
```
mkdir manual
```


## 3.5. Verify our work

Check if we have done everything so far correctly.

Type the following command to see the tree of our workspace directory. If the terminal says that it does not have the command `tree` and suggests a way to install it, please do so to install command `tree`.
```
tree $HOME/STM32MPU_workspace/
```

The terminal should show something like this
```

```



# 4. Install Tools


## 4.1. STM32CubeProgrammer (STM32CubeProg)

### 4.1.1. What is _STM32CubeProgrammer_ Tool and what does it do

The STM32CubeProgrammer is used to partition our SD card. 

### 4.1.2. STM32CubeProgrammer installation steps

We will install the STM32CubeProgrammer **version 2.16.0** for our project. 

So, we locate to directory `$HOME/STM32MPU_workspace/STM32MPU-Tools`
```
cd $HOME/STM32MPU_workspace/STM32MPU-Tools/
```

Create directory `STM32CubeProgrammer-2.16.0`, this is where we will install STM32CubeProgrammer version 2.16.0 to.
```
mkdir STM32CubeProgrammer-2.16.0
```

Go to website [STM32CubeProgrammer software download page](https://www.st.com/en/development-tools/stm32cubeprog.html#get-software).

This step requires you to create an ST account. Luckily, we can create a free ST account.

Download version **2.16.0** for **Linux** like in the following image. 

![STM32CubeProgrammer software v2.16.0 for Linux](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/88187d04-0f3f-4d11-951e-74084935a9f2)

Normally, the software should be downloaded as an archive file `en.stm32cubeprg-lin-v2-16-0.zip` in directory `$HOME/Downloads/`.

![downloaded archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0780c2af-a8f5-4287-8d1c-5755c026393f)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.stm32cubeprg-lin-v2-16-0.zip` to our directory `$HOME/STM32MPU_workspace/tmp` created earlier.
```
mv en.stm32cubeprg-lin-v2-16-0.zip $HOME/STM32MPU_workspace/tmp
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/tmp`.
```
cd $HOME/STM32MPU_workspace/tmp
```

Now, uncompress the archive file `en.stm32cubeprg-lin-v2-16-0.zip`.
```
unzip en.stm32cubeprg-lin-v2-16-0.zip
```
The above command should generate the STM32CubeProgrammer installers.

Execute this command to run the installer.
```
./SetupSTM32CubeProgrammer-2.16.0.linux
```

The following screenshots are obtained after executing the above command.

![loading screen](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/4a5fe52c-c929-4c87-bc50-f5bce9d84153)

![welcome page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0c108b3b-a67a-434b-b4c2-58d64ce9e904)

Click `Next` until you reach the "select installation path" screen.

Click on the `Browse...` button.

![installation path](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/321004be-0fdd-4e1b-a089-188566581642)

Select the path to `$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0`. The following image shows what we did.

![choose installation path](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/0e3a0816-d604-4a6b-a53f-ccb0992e2a48)

When you reach the "Shortcuts setup" screen, just leave everything as default (don't change anything).

![Shortcuts setup screen](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/30aa5876-0263-4226-9d7c-fe9fb8e3c23b)

When you are done, next step is to add the STM32CubeProgrammer binary path to your PATH environment variable.
```
export PATH=$HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeProgrammer-2.16.0/bin:$PATH
```

Execute this command to check if the STM32CubeProgrammer tool is properly installed.
```
STM32_Programmer_CLI --h
```

The terminal should return something like this:

![success installation](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/85b8022e-8bae-474d-a626-5c83b8529f3b)

After installation, the STM32CubeProgrammer shortcut in your Desktop would look greyed-out like the following image.

![greyed-out shortcut](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/3bf51e88-fcf8-4f3b-b0f3-36b49aa97950)

Just righ-click on it and choose "Allow Launching".

![Allow Launching](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/771211b2-2910-4d84-867e-1044c156e0e3)

### Launch STM32CubeProgrammer

... to be continued ...


## 4.2. STM32CubeIDE

### 4.2.1. What is STM32CubeIDE and what does it do

... to be continued ...

### 4.2.2. STM32CubeIDE installation steps

Go to ST's [STM32CubeIDE download page](https://www.st.com/en/development-tools/stm32cubeide.html#get-software).

Download _STM32CubeIDE Debian Linux Installer_ version **1.15.0** like the following image.

The reason choosing Debian Linux Installer is because of the fact that Ubuntu is Debian based.

![STM32CubeIDE download page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/2900a4f2-098e-4fc3-a8ae-fdc3df6259b0)

Normally, the software should be downloaded as an archive file `en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip` in directory `$HOME/Downloads/`.

![downloaded STM32CubeIDE archive file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/b209f327-4615-441e-bfe7-69d670157290)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip`to our directory `$HOME/STM32MPU_workspace/tmp` created earlier in [this section](https://github.com/sttinguye/esps_with_stm32mp1/wiki#53-create-our-workspace).
```
mv en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip $HOME/STM32MPU_workspace/tmp
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/tmp`.
```
cd $HOME/STM32MPU_workspace/tmp
```

Next, uncompress the archive file `en.stm32cubeprg-lin-v2-16-0.zip`.
```
unzip en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip
```

Execute the extracted script to begin installing.
```
sudo sh ./st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh
```

After executing the above command, the terminal will display lots of things. You can press `q` on your keyboard to skip those and go straight to the prompt `I ACCEPT (y) / I DO NOT ACCEPT (N) [N/y]`. Remember to press `y` and hit `Enter`.

Additionally, your terminal may display the following
```
N: Download is performed unsandboxed as root as file '/home/tin/STM32MPU_workspace/tmp/makeself_dir_KY59SV/segger-jlink-udev-rules-7.94h-linux-all.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)
STM32CubeIDE installed successfully
```
It is just a warning, STM32CubeIDE is still installed successfully. You can read more about this in [this article](https://linuxconfig.org/understanding-the-download-is-performed-unsandboxed-as-root-apt-error-in-ubuntu).

STM32CubeIDE is now successfully installed in directory `/opt/st/stm32cubeide_1.15.0`.

> [!TIP]
> In case you did something wrong accidentally, you can type the following commands to uninstall STM32CubeIDE.
> ```
> sudo apt-get remove st-stm32cubeide-1.15.0 st-stlink-udev-rules st-stlink-server segger-jlink-udev-rules
> ```

Execute this command to have a shortcut of STM32CubeIDE on our Desktop.
```
cp /usr/share/applications/st-stm32cubeide-1.15.0.desktop $HOME/Desktop
```

Finally, allow the Launcher to be launched.
![Allow Launching for STM32CubeIDE](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/46a1a0ae-4230-4fa0-b9ab-bbb805d0659a)

### 4.2.3. Launch STM32CubeIDE

... to be continued ...


## 4.3. STM32CubeMX

### 4.3.1. What is STM32CubeMX and what does it do

... to be continued ...

### 4.3.2. STM32CubeMX installation steps

Go to [STM32CubeMX download page](https://www.st.com/en/development-tools/stm32cubemx.html).

Download _STM32Cube init code generator for Linux_ version **6.11.0** like the following image. We chose version 6.11.0 because the latest version at this time, 6.11.1, is having error installing on Ubuntu 22.04.

![STM32CubeMX version 6.11.0 download page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/a76a76bf-71a1-40f6-bbe6-9f50f1cf7542)

Normally, the software should be downloaded as an archive file `en.stm32cubemx-lin-v6-11-0.zip` in directory `$HOME/Downloads/`.

![downloaded STM32CubeMX zip file](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/9877cf0a-a9b0-4a20-9c53-d7d6714c3c7e)

If that is the case, then on your terminal, type the following command to locate to directory `$HOME/Downloads/`.
```
cd $HOME/Downloads/
```

Next, we move the archive file `en.stm32cubemx-lin-v6-11-0.zip` to our directory `$HOME/STM32MPU_workspace/tmp` created earlier.
```
mv en.stm32cubemx-lin-v6-11-0.zip $HOME/STM32MPU_workspace/tmp
```

On your terminal, type the following commands to locate to directory `$HOME/STM32MPU_workspace/tmp`.
```
cd $HOME/STM32MPU_workspace/tmp
```

Next, uncompress the archive file `en.stm32cubemx-lin-v6-11-0.zip`.
```
unzip en.stm32cubemx-lin-v6-11-0.zip
```

Result is a setup file named `SetupSTM32CubeMX-6.11.0`.

Run this command the make the setup file executable.
```
sudo chmod 755 SetupSTM32CubeMX-6.11.0
```

One thing to note is that _STM32CubeMX_ embeds the Java Runtime Environment (JRE) required for its execution and no longer uses the one installed on the user machine. So, if you run into errors such as `Please install Java JRE 17.0.6 or a more recent version` or similar then something is wrong.

Because the _STM32CubeMX_ embeds the JRE by including the directory `jre` in the archive file that we just unzip. You can check this by running the command `ls`:
```
tin@w530:~/STM32MPU_workspace/tmp$ ls
en.stm32cubemx-lin-v6-11-0.zip
en.stm32cubeprg-lin-v2-16-0.zip
en.st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh.zip
hello
hello.c
jre
Readme.html
SetupSTM32CubeMX-6.11.0
SetupSTM32CubeProgrammer-2.16.0.exe
SetupSTM32CubeProgrammer-2.16.0.linux
st-stm32cubeide_1.15.0_20695_20240315_1429_amd64.deb_bundle.sh
```

> [!TIP]
> If you ran into error `Please install Java JRE 17.0.6 or a more recent version` or similar, installing `openjdk-17-jre` and `openjdk-17-jdk` by running `sudo apt install openjdk-17-jdk openjdk-17-jre` will ${\color{red}NOT}$ help.
> 
> One possible solution is to give the execute permisson to the files inside directory `jre`. So you can run the following command:
> ```
> sudo chmod 755 jre/bin/*
> ```

Finally, run the setup file.
```
sudo ./SetupSTM32CubeMX-6.11.0
```

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/cf359641-9d39-47c3-8868-5bdbe54762c8)

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/43287e77-eff8-4035-801b-98c75e01cc4b)

`/home/tin/STM32MPU_workspace/STM32MPU-Tools/STM32CubeMX`

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/01a4717e-f127-4634-8e59-352d717f8268)

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/fbc0e53b-ceb9-4e52-9a19-c3e65c7040cc)

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/aaa37ef8-ae0c-49e5-844f-cf5f9cb44545)

![image](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/2deaed0e-b6f3-4374-ba57-0fe9dae5498b)

### 4.3.3. Launch STM32CubeMX
```
cd %HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeMX/
./STM32CubeMX
```