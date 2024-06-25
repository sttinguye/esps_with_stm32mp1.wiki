There are two ways (boot modes) to load the firmware into the Arm® Cortex®-M4 coprocessor:

    the production boot mode (the firmware is loaded into the coprocessor by the Arm® Cortex®-A7 processor running the Linux® distribution,
    the engineering boot mode (the firmware is loaded from the IDE).

The [How to use engineering and production modes](https://wiki.st.com/stm32mpu/wiki/How_to_use_engineering_and_production_modes) article details the differences between these two different boot modes, and suggests the boot mode to use depending on the development phase.


## Installing STM32CubeMX


Go to [STM32CubeMX download page](https://www.st.com/en/development-tools/stm32cubemx.html).

Download _STM32Cube init code generator for Linux_ version **6.11.0** like the following image. We chose version 6.11.0 because the latest version at this time, 6.11.1, is having error installing on Ubuntu 22.04.

![STM32CubeMX version 6.11.0 download page](https://github.com/sttinguye/esps_with_stm32mp1/assets/131980841/a76a76bf-71a1-40f6-bbe6-9f50f1cf7542)

Normally, the software should be downloaded as an archive file `en.stm32cubemx-lin-v6-11-1.zip` in directory `$HOME/Downloads/`.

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

Launch
```
cd %HOME/STM32MPU_workspace/STM32MPU-Tools/STM32CubeMX/
./STM32CubeMX
```





```
cd /usr/local/Cube-M4-examples/STM32MP157C-DK2
```












```

```

```

```



```

```



```

```




```

```

```

```



```

```



```

```




```

```

```

```



```

```



```

```




```

```

```

```



```

```



```

```




```

```

```

```



```

```



```

```




```

```
