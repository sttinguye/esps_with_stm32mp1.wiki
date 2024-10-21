The STM32MP157C-DK2 has 2 cores: A7 core and M4 core.

There are 2 ways to flash the M4 core: use **Production boot mode** (default mode) or **Engineering boot mode**.

* **Production boot mode**: The A7 core running Linux loads firmware into M4 core.
* **Engineering boot mode**: The IDE flashes the M4 core.



# 1. Run Examples from the Starter Package


## 1.1. Location and structure of the Examples in filesystem

This image shows a directory structure of STM32CubeMPU Package.

![STM32CubeMPUPackageLinuxStructurev](https://github.com/user-attachments/assets/0e0926a5-6cf6-4b46-afa3-eac02014f380)


## 1.2. How to run examples

When the ${\color{green}target}$ is booting.

![image](https://github.com/user-attachments/assets/dce9e6ac-6f70-4198-89a9-d8c71d50beb9)

Choose boot mode `stm32mp157c-dk2-m4-examples`

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cd /usr/local/Cube-M4-examples/STM32MP157C-DK2/
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:/usr/local/Cube-M4-examples/STM32MP157C-DK2# ls -l *
Applications:
total 3
drwxr-xr-x 3 root root 1024 May 15  2023 CoproSync
drwxr-xr-x 3 root root 1024 May 15  2023 FreeRTOS
drwxr-xr-x 5 root root 1024 May 15  2023 OpenAMP

Demonstrations:
total 1
drwxr-xr-x 3 root root 1024 May 15  2023 AI_Character_Recognition

Examples:
total 14
drwxr-xr-x 3 root root 1024 May 15  2023 ADC
drwxr-xr-x 3 root root 1024 May 15  2023 CRC
drwxr-xr-x 3 root root 1024 May 15  2023 CRYP
drwxr-xr-x 3 root root 1024 May 15  2023 Cortex
drwxr-xr-x 3 root root 1024 May 15  2023 DMA
drwxr-xr-x 3 root root 1024 May 15  2023 GPIO
drwxr-xr-x 3 root root 1024 May 15  2023 HASH
drwxr-xr-x 3 root root 1024 May 15  2023 I2C
drwxr-xr-x 3 root root 1024 May 15  2023 LPTIM
drwxr-xr-x 3 root root 1024 May 15  2023 PWR
drwxr-xr-x 6 root root 1024 May 15  2023 SPI
drwxr-xr-x 3 root root 1024 May 15  2023 TIM
drwxr-xr-x 5 root root 1024 May 15  2023 UART
drwxr-xr-x 3 root root 1024 May 15  2023 WWDG
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:~# cd /usr/local/Cube-M4-examples/STM32MP157C-DK2/Examples/ADC/ADC_SingleConversion_TriggerTimer_DMA
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:/usr/local/Cube-M4-examples/STM32MP157C-DK2/Examples/ADC/ADC_SingleConversion_TriggerTimer_DMA# ls
README	fw_cortex_m4.sh  lib
```

* `fw_cortex_m4.sh`: script to start / stop firmware
* `README`: all information about example

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:/usr/local/Cube-M4-examples/STM32MP157C-DK2/Examples/ADC/ADC_SingleConversion_TriggerTimer_DMA# ls -l lib/firmware/
total 48
-rwxr-xr-x 1 root root 217788 May 15  2023 ADC_SingleConversion_TriggerTimer_DMA.elf
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:/usr/local/Cube-M4-examples/STM32MP157C-DK2/Examples/ADC/ADC_SingleConversion_TriggerTimer_DMA# ./fw_cortex_m4.sh start
fw_cortex_m4.sh: fmw_name=ADC_SingleConversion_TriggerTimer_DMA.elf
[ 1112.657398] remoteproc remoteproc0: powering up m4
[ 1112.662041] remoteproc remoteproc0: Booting fw image ADC_SingleConversion_TriggerTimer_DMA.elf, size 217788
[ 1112.671728] remoteproc remoteproc0: header-less resource table
[ 1112.676485] remoteproc remoteproc0: no resource table found for this firmware
[ 1112.683737] remoteproc remoteproc0: header-less resource table
[ 1112.724843] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:timer@40000000 (ops 0xc0e2286c)
[ 1112.761417] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:i2c@40015000 (ops 0xc0e2286c)
[ 1112.795038] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:dac@40017000 (ops 0xc0e2286c)
[ 1112.823864] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:serial@40018000 (ops 0xc0e2286c)
[ 1112.841671] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:timer@44000000 (ops 0xc0e2286c)
[ 1112.874241] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:spi@44005000 (ops 0xc0e2286c)
[ 1112.918791] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:dma@48001000 (ops 0xc0e2286c)
[ 1112.968974] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:adc@48003000 (ops 0xc0e2286c)
[ 1112.985586] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:hash@4c002000 (ops 0xc0e2286c)
[ 1112.996198] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:rng@4c003000 (ops 0xc0e2286c)
[ 1113.007564] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:crc@4c004000 (ops 0xc0e2286c)
[ 1113.019048] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:cryp@4c005000 (ops 0xc0e2286c)
[ 1113.030846] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:button (ops 0xc0e2286c)
[ 1113.041290] rproc-srm-core 10000000.m4:m4_system_resources: bound 10000000.m4:m4_system_resources:m4-led (ops 0xc0e2286c)
[ 1113.052488] remoteproc remoteproc0: remote processor m4 is now up
```

On ${\color{green}target's \space terminal}$, enter:
```
root@stm32mp1:/usr/local/Cube-M4-examples/STM32MP157C-DK2/Examples/ADC/ADC_SingleConversion_TriggerTimer_DMA# ./fw_cortex_m4.sh stop
fw_cortex_m4.sh: fmw_name=ADC_SingleConversion_TriggerTimer_DMA.elf
[ 1193.794494] remoteproc remoteproc0: warning: remote FW shutdown without ack
[ 1193.818196] remoteproc remoteproc0: stopped remote processor m4
```



# 2. Run Examples from the Developer Package

Run an existing example using the STM32CubeIDE.


## 2.1. Disconnect the "picocom" console

If there is an active picocom session with the board, press a combination of `[Ctrl][a]` then `[Ctrl][x]` to exit the session.


## 2.2. Open STM32CubeIDE and load an existing project

Start STM32CubeIDE.

![image](https://github.com/user-attachments/assets/34035b51-5d9c-43c4-8cb6-26000e70e757)

Choose the default Workspace.

![image](https://github.com/user-attachments/assets/c72dba5a-4c65-48b1-8518-f3db0ac168b5)

If it is your first time opening STM32CubeIDE, the "Information Center" Tab/Page will appear like the following image

![1200px-STM32CubeIDE_info](https://github.com/user-attachments/assets/b6c18864-241f-48fe-b8dd-f40fc5c5df00)

Close it.

The "Project Explorer" view will appear.

![image](https://github.com/user-attachments/assets/5aaa3c00-7725-49b7-b2f2-5263460f3dee)

Open the import screen `File` > `Import...` and select `Existing Project into Workspace`

![image](https://github.com/user-attachments/assets/83221fb8-eab5-4341-8f0d-1652b6216b6c)

![image](https://github.com/user-attachments/assets/14307071-1bd2-4fb2-ad1c-dd99697fa64b)

Browse and select `OpenAMP_TTY_echo` application example in the folder matching your board 

The authors' path to the `OpenAMP_TTY_echo` example is `/home/tin/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/STM32Cube_FW_MP1_V1.6.0/Projects/STM32MP157C-DK2/Applications/OpenAMP/OpenAMP_TTY_echo/STM32CubeIDE`.

STM32CubeIDE brings a specific project structure for dual core devices such as STM32MP1. A top level project contains sub-projects for each core.

Here OpenAMP_TTY_echo top project contains OpenAMP_TTY_echo_CM4 sub project. Keep the 2 projects selected and click on "Finish".

![image](https://github.com/user-attachments/assets/4244d4c2-318d-438b-b320-ff6a478d6c57)

The `OpenAMP_TTY_echo` project is opened and you can browse inside using the left panel.

![image](https://github.com/user-attachments/assets/9524ac52-d12a-4de8-a3a2-10d32094b67e)

The following is the further explanation.

![IDE_ExampleOpen](https://github.com/user-attachments/assets/b8450899-08fa-49ed-9849-ee290d8c5f69)


## 2.3. Build the firmware (part 1)

Select project `OpenAMP_TTY_Echo_CM4` and right-click, the menu will appear, choose `Build Project`.

![image](https://github.com/user-attachments/assets/aa668f05-2436-4e91-978d-922fc97f9321)

BOOM! Compiler error.

![image](https://github.com/user-attachments/assets/0fc855d1-e322-42d9-9eb4-3cb18f56b957)

The reason is that `caddr_t` is an obsolete typedef. Therefore, it is [recommended to replace it by void*](https://stackoverflow.com/questions/6381526/what-is-the-significance-of-caddr-t-and-when-is-it-used).

So we can either replace all `caddr_t` by `void*` or downgrade our toolchain.

Recall that when we [install STM32CubeMPU Package](https://github.com/sttinguye/esps_with_stm32mp1/wiki/4.-Setup-Developer-Package-for-the-STM32MP157C%E2%80%90DK2#42-install-the-stm32cubempu-package), we chose version **1.6.0**.

According to [STM32CubeMPU Package v1.6.0 release note](https://htmlpreview.github.io/?https://github.com/STMicroelectronics/STM32CubeMP1/blob/master/Release_Notes.html), the compatible toolchain is **10.3 GCC**.

![image](https://github.com/user-attachments/assets/4fff2807-c598-409d-ad71-d8a42cded8fd)

Our STM32CubeIDE version **1.15.0** has **GCC version 12.3**, which is stricter on obsolete typedefs.

In our project, we decided to downgrade the **GCC toolchain to version 10.3**.


## 2.4. Downgrade GCC toolchain to version 10.3

Select project `OpenAMP_TTY_Echo_CM4` and right-click, the menu will appear, choose `Properties`.

![image](https://github.com/user-attachments/assets/46023770-2d80-4c89-ab0d-28b00729bed3)

Find `C/C++ Build` -> `Settings` -> `MCU Toolchain`, click on `Open Toolchain Manager...` like the following image.

![image](https://github.com/user-attachments/assets/963b4b31-c794-41d3-a0ea-68cfe401330d)

If it is your first time clicking on `Open Toolchain Manager...`, you need to wait for it to fetch the available toolchains like the following image.

![image](https://github.com/user-attachments/assets/8e440a9c-56e4-4dba-88ad-ae05239459e0)

After finishing fetching available toolchains, find and choose `GNU Tools for STM32 (10.3-2021.10)` like the following image.

![image](https://github.com/user-attachments/assets/488d7328-0e08-49f1-856a-9480f01ef8c3)

Click `Install`.

This window like the following image will show up.

![image](https://github.com/user-attachments/assets/55adc9a2-6732-45ca-99fe-14ecc2fe594b)

Click `Next`.

This window like the following image will show up.

![image](https://github.com/user-attachments/assets/edfa5256-5a82-4da9-8844-4836735828ab)

Click `Next`.

"Review License" window will show up, choose `I accept the terms of the license agreements` and click `Finish`.

![image](https://github.com/user-attachments/assets/b29e35a6-13c8-433f-b385-419a6a364d31)

You need to wait for a couple of minutes for the installation process to finish.

![image](https://github.com/user-attachments/assets/f2aa4394-520c-4a9b-98ae-9955798039e2)

Restart the STM32CubeIDE.

Go to `Toolchain Manager` again. Click `GNU Tools for STM32 (10.3-2021.10)`, then click `Set Default` like the following image.

![image](https://github.com/user-attachments/assets/d55d7897-b31d-48ee-a459-7d5f6836cea9)

Finally, click `Apply and Close`.

The Settings window should display `10.3-2021.10` like the following image.

![image](https://github.com/user-attachments/assets/506be056-f545-4da6-8b29-3396d90973aa)

Click `Apply and Close`.


## 2.5. Build the firmware (part 2)

Select project `OpenAMP_TTY_Echo_CM4` and right-click, the menu will appear, choose `Build Project`.

![image](https://github.com/user-attachments/assets/aa668f05-2436-4e91-978d-922fc97f9321)

"Build" is finished with no error

![image](https://github.com/user-attachments/assets/98147f29-37fb-4ee7-9a45-9862779748ce)


## 2.6. Check connection to the board

STM32CubeIDE requires to be connected to Linux running on STM32MP1 device though serial connection.

This connection is automatically detected and configured when you have put cable on ST-Link port and board has booted.

You can check you can get Linux log and prompt by clicking on the "STM32 butterfly" button: 

![STM32CubeIDE_ConsoleButton](https://github.com/user-attachments/assets/aa8770bd-fee1-48e3-a989-03a7972d2bf1)

Connection is correct if Linux log or prompt are displayed in the console windows.

![image](https://github.com/user-attachments/assets/321849ea-8d97-4e65-b4b9-e3aa03f2d273)


## 2.7. How to debug Core M4 using STM32CubeIDE

Select project `OpenAMP_TTY_Echo_CM4` and right-click, the menu will appear, choose `Debug As` and `STM32 C/C++ Application`. It will open the "Edit Configuration" window.

![image](https://github.com/user-attachments/assets/2ec60262-ba16-43b0-be69-3c8c90459452)

Now, choose the tab `Debugger`:

![image](https://github.com/user-attachments/assets/39ba9ea9-5bdd-4c66-90eb-3d08295496ed)

You will see that `Thru Linux core (production mode)` is selected, and the IP address.

![image](https://github.com/user-attachments/assets/24efad71-58a7-4e94-a058-9c68b80fec65)

Click `Apply`, then `OK`.

If this is your first time running the Debugger, STM32CubeIDE will show this dialog asking if you want to update ST-Link. Press `Yes`.

![ST-Link update ask](https://github.com/user-attachments/assets/4cda3c43-5a75-4c2f-a412-467c7af4f4a5)

Then this dialog will appear.

![ST-Link update info](https://github.com/user-attachments/assets/57de2035-df01-47ce-9153-1525a92d831f)

Click `Open in Update Mode`, the information will be updated.

![ST-Link update dialog after being clicked "Open in Update Mode"](https://github.com/user-attachments/assets/cf1fbec8-a1bd-4a6e-8b95-325fe25cb3ed)

Now, click `Upgrade`. The dialog will say "Upgrade successful"

![ST-Link update dialog after being clicked "Upgrade"](https://github.com/user-attachments/assets/2b24cd78-2363-485c-b5b8-5a3bc592b948)

Click `X` to turn off the dialog.

Select project `OpenAMP_TTY_Echo_CM4` again and right-click, the menu will appear, choose `Debug As` and `STM32 C/C++ Application`. The IDE will display this dialog telling you that the firmware is being loaded.

![how to click Debug AS](https://github.com/user-attachments/assets/99fef062-0e14-4989-afc3-bf624d655d27)

Then it asks you to switch Perspective, click `Switch`.

![Debug Perspective](https://github.com/user-attachments/assets/050ad797-695e-4833-9fb8-6092844c168a)

Finally, you can use use the Debugger like normal.

![image](https://github.com/user-attachments/assets/55c2ebaa-c874-4a00-a011-b877c128ceb0)


## 2.8. Test the example firmware

The `OpenAMP_TTY_Echo_CM4` firmware do the following:

* Core M4 initializes OpenAMP middle ware which initializes/configures IPCC peripheral through HAL and setup `openamp-rpmsg` framework.
* Core M4 creates 2 rpmsg channels for 2 virtual UART instances (UART0 and UART1),
* Core M4 is waiting for messages from Core A7 on these both channels
* When Core M4 receives a message on 1 Virtual UART instance/rpmsg channel, it sends the message back to Core A7 on the same Virtual UART instance.

Now, click the "STM32 butterfly" button to open the console (mentioned in previous section):

![STM32MP1 console](https://github.com/user-attachments/assets/dbba783c-1cb9-4abe-955c-55c0643d994c)

Enter this command `cat /sys/class/remoteproc/remoteproc0/state` to see if the example is running. The console returns `running`.
```
root@stm32mp1:~# cat /sys/class/remoteproc/remoteproc0/state
running
```

This is because we are in the Debugging session.

Enter following commands:

* Initialize the `ttyRPMSG0` configuration
```
root@stm32mp1:~# stty -onlcr -echo -F /dev/ttyRPMSG0
```

* Read constantly the `ttyRPMSG0` channel in background
```
root@stm32mp1:~# cat /dev/ttyRPMSG0 &
```

* Send a message on one `ttyRPMSG0` channel.
```
root@stm32mp1:~# echo "Hello Virtual UART0" > /dev/ttyRPMSG0
```

The console returns the echo on the same `ttyRPMSG0` channel.
```
root@stm32mp1:~# echo "Hello Virtual UART0" > /dev/ttyRPMSG0
Hello Virtual UART0
```

We can perform the same steps with the `ttyRPMSG1` channel:

* Initialize the `ttyRPMSG1` configuration
```
root@stm32mp1:~# stty -onlcr -echo -F /dev/ttyRPMSG1
```

* Read constantly the `ttyRPMSG1` channel in background
```
root@stm32mp1:~# cat /dev/ttyRPMSG1 &
```

* Send a message on one `ttyRPMSG1` channel.
```
root@stm32mp1:~# echo "Hello Virtual UART1" > /dev/ttyRPMSG1
```

The following image display expected result:

![result on console](https://github.com/user-attachments/assets/5ae2d0b2-2f12-4124-8b3d-0ad9cedaaa36)

Finally, we terminate the Debug session by pressing the "Terminate button":

![terminate Debug session](https://github.com/user-attachments/assets/3a1332f6-b289-4515-aef7-d2c02310a9dd)


## 2.9. Modify the firmware

The original firmware example receives a message for the host on one channel and acknowledge by returning the same message to the host on the same channel

As this is not so obvious on which channel the message is received, we can modify the firmware in order to add an indication to know what is the channel that is receiving the message. 

Modify the while(1) loop of main.c original code as follow: 
```
/* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {

	  OPENAMP_check_for_message();

	  /* USER CODE END WHILE */
	  if (VirtUart0RxMsg)
	  {
		  char msg_to_transmit[MAX_BUFFER_SIZE];
		  int msg_size = 0;

		  VirtUart0RxMsg = RESET;

		  msg_size = snprintf(msg_to_transmit, MAX_BUFFER_SIZE, "Channel RPMSG0: ");
		  msg_size += snprintf(msg_to_transmit + msg_size, MAX_BUFFER_SIZE, "%s\n", VirtUart0ChannelBuffRx);
		  log_info("size of the message to transmit = %d bytes\n", msg_size);
		  VIRT_UART_Transmit(&huart0, (uint8_t*)msg_to_transmit, msg_size);
	  }

	  if (VirtUart1RxMsg)
	  {
		  char msg_to_transmit[MAX_BUFFER_SIZE];
		  uint16_t msg_size = 0;

		  VirtUart1RxMsg = RESET;

		  msg_size = snprintf(msg_to_transmit, MAX_BUFFER_SIZE, "Channel RPMSG1: ");
		  msg_size += snprintf(msg_to_transmit + msg_size, MAX_BUFFER_SIZE, "%s\n", VirtUart1ChannelBuffRx);
		  log_info("size of the message to transmit = %d bytes\n", msg_size);
		  VIRT_UART_Transmit(&huart1, (uint8_t*)msg_to_transmit, msg_size);
	  }

	  /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
```

Save it.


## 2.10. Test the modified firmware

Select project `OpenAMP_TTY_Echo_CM4` and right-click, the menu will appear, choose `Debug As` and `STM32 C/C++ Application`.

Click the "STM32 butterfly" button to open the console (mentioned in previous section).

Type the following commands:

* Initialize the `ttyRPMSG0` and `ttyRPMSG1` configurations
```
root@stm32mp1:~# stty -onlcr -echo -F /dev/ttyRPMSG0
root@stm32mp1:~# stty -onlcr -echo -F /dev/ttyRPMSG1
```

* Read constantly the ttyRPMSG0 and ttyRPMSG1 channels in background
```
root@stm32mp1:~# cat /dev/ttyRPMSG0 &
root@stm32mp1:~# cat /dev/ttyRPMSG1 &
```

* Send a message on the `ttyRPMSG0` channel and check the echo log
```
root@stm32mp1:~# echo "Hello Virtual UART0" > /dev/ttyRPMSG0
Channel RPMSG0: Hello Virtual UART0
```

* Send a message on the `ttyRPMSG1` channel and check the echo log
```
root@stm32mp1:~# echo "Hello Virtual UART1" > /dev/ttyRPMSG1
Channel RPMSG1: Hello Virtual UART1
```

> [!TIP]
> When the firmware is running, you can output log from the firmware by using the following command:
```
root@stm32mp1:~# cat /sys/kernel/debug/remoteproc/remoteproc0/trace0
```

The following image shows expected result:

![image](https://github.com/user-attachments/assets/327649d5-79fa-40e7-b320-8356ff567eef)
