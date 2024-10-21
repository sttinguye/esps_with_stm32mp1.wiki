



# 1. Create a new Project


## 1.1. First attempt to create new Project

**Step 1:** Go to `[File]` -> `[New]` -> `[STM32 Project]`.

![Menu option for a new STM32 project ](https://github.com/user-attachments/assets/92168a3f-5eaa-4c50-b52c-a66daa917924)

**Step 2:** Find the Commercial Part Number `STM32MP157CAC3`, then click `Next`:

![Commercial Part Number STM32MP157CAC3](https://github.com/user-attachments/assets/0edabd09-fbc4-417d-b119-c9a1d38d258c)

You may wonder why not just type in `STM32MP157C-DK2`. The reason is that the board `STM32MP157C-DK2` is dis-continued (but the chip is still supported) so we have to type in the Commercial Part. You may still wonder next why the number `STM32MP157CAC3`.

According to [ST's article on STM32 MPU boards](https://wiki.st.com/stm32mpu/wiki/Category:STM32_MPU_boards#More_about_STM32MP15_boards), the Commercial Part Number of the board `STM32MP157C-DK2` is `STM32MP157CAC3`.

![image](https://github.com/user-attachments/assets/52f33c58-9c74-454e-8ecd-e699bf2fa785)

Additionally, ST's document, the UM2534 (User Manual of STM32MP157C-DK2 board), also states `STM32MP157CAC3`:

![image from UM2534](https://github.com/user-attachments/assets/76d06185-2f63-48fb-aca8-4caaa6f25f8c)

**Step 3:** After clicking `Next`, type in Project Name `spectrumAnalyzer`:

![project name spectrumAnalyzer](https://github.com/user-attachments/assets/0813a790-a0bd-46fa-8045-a8326b107923)

**Step 4:** Click `Next`, this dialog will appear:

![Firmware Library Package Setup dialog](https://github.com/user-attachments/assets/9b5686e7-d3fd-46f8-8946-a2ca2003a373)

**Step 5:** Keep default settings and click `Finish`. Wait for the IDE to loads:

![waiting IDE to load](https://github.com/user-attachments/assets/d8fa4a4c-5fc9-4b04-b4fa-07980eede6bb)

If this is your first time creating a new project in STM32CubeIDE, it will ask you to log in your ST account to update the software:

![login request](https://github.com/user-attachments/assets/d2a02743-5404-4134-ab22-1ac1d3df090e)

Then it says it could not generate code because of missing firmware.

![could not generate code](https://github.com/user-attachments/assets/a396c867-1506-47ce-b072-9079b02d89f3)

So you can log in by clicking here in the following image:

![log in ST account](https://github.com/user-attachments/assets/5389b4d2-8870-4e92-b6a4-d5f59708dd9e)

However, after logging in, it will say there is some authentication error, and it require you to configure the network.

![authentication erro](https://github.com/user-attachments/assets/2e10982e-dca6-4e09-b9c5-2e68f1ab5043)

You can have a look at your network by doing like the following image:

![Preferences](https://github.com/user-attachments/assets/7dc87e22-8748-464a-b98a-de9dd1661635)

On our machine, it shows this, which is normal:

![network connection](https://github.com/user-attachments/assets/b61b5dd6-fb88-45f7-aefe-97e48fa972d2)

We can check by heading to `STM32Cube` -> `Firmware Updater` like the following image:

![Firmware Updater](https://github.com/user-attachments/assets/34f2a6ef-a483-447e-86af-db2c421d8029)

Click on `Check Connection`, this dialog will say that Connection OK:

![Firmware Updater: connection OK](https://github.com/user-attachments/assets/f6dcdcae-3eac-4335-904e-82906055a695)

This result contradicts the Authentication Error Dialog appeared above. So we researched this error on Google and found out that this is a [known problem that ST has not fixed entirely](https://community.st.com/t5/stm32cubeide-mcus/myst-login-issue-in-stm32cubeide/td-p/575447).

**Our solution**: turn off STMCubeIDE, open it again, and this time we must log in as the first step. If the login is not successful, turn off STM32CubeIDE, and repeat until the login is successful like the following image.

![successful authentication](https://github.com/user-attachments/assets/90958017-280c-4f72-a1e2-6b8404afc2eb)

On our machine, the first time we turn off and open STM32CubeIDE again, then login is successful.

Now, delete your "spectrumAnalyzer" project because it is not complete.

![delete project p1](https://github.com/user-attachments/assets/79159871-00c2-4d48-aee3-ec42a2661a30)

![delete project p2](https://github.com/user-attachments/assets/983e373f-c0d3-42d0-8b42-a28b146a478d)


## 1.2. How to create a new Project error-free

If you have not logged in your ST account in STM32CubeIDE yet, and you have already opened STM32CubeIDE.

Please turn off STM32CubeIDE. Then open STM32CubeIDE again.

The first thing you need to do is log in your ST account. If this step is not successful, you need to turn off and open STM32CubeIDE again.

If you have successfully 

![successful authentication](https://github.com/user-attachments/assets/90958017-280c-4f72-a1e2-6b8404afc2eb)

Now, go from **Step 1** to **Step 5** again in the above section.

After clicking `Finish` and waiting for a while you will see that STM32CubeIDE seems to freeze like this image:

![project creation stuck](https://github.com/user-attachments/assets/91a78a94-d3fd-4962-a6e4-b35c127fa15b)

Actually it generates a small dialog about "OpenSTLinux Setup" that is behind the dialog in the image. You need to drag the big dialog to the right to reveal the small dialog:

![drag the dialog to see that there is another dialog behind](https://github.com/user-attachments/assets/57741a6b-7d01-4e06-864a-4777f080a9c7)

Click `No (Possibly later)`.



# 2. Setup OpenSTLinux

Choose `Setup OpenSTLinux` like the following image.

![Setup OpenSTLinux](https://github.com/user-attachments/assets/0ed1cd9c-83ad-416a-a5db-6c9064cd613e)

If this is your first time setting up OpenSTLinux, you will get this warning like the following image. Choose Continue.

![first time setting up OpenSTLinux](https://github.com/user-attachments/assets/3484787a-c257-47ba-9161-8a88f9927af0)

Click Next.

![agree to install plugin](https://github.com/user-attachments/assets/02792eee-d7d3-47eb-a909-20901dd8269a)

Click Next.

![review install](https://github.com/user-attachments/assets/e8d6e0da-a57a-450d-b3cb-73ed31a47367)

Choose agree and press Finish.

![review license](https://github.com/user-attachments/assets/ab856f35-2a4f-41c6-8f1a-7b66d80869b0)

Insert the path `/home/<user>/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`. So the authors inserted `/home/tin/STM32MPU_workspace/STM32MPU-Ecosystem-v5.0.0/Developer-Package/SDK`.

![locate the package](https://github.com/user-attachments/assets/3c7698b1-ad66-42ad-9c1a-5db7f9432df4)

Click Apply and Close and you are done.
