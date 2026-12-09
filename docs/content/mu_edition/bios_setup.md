# BIOS Setup

## Entering BIOS Setting

* Power on or reboot LattePanda.

* Press **++del++** key continuously to enter into BIOS menu before you see the LattePanda logo on the splash screen. 

    ![](../../assets/images/lp_boot_logo.webp)

## Adjusting TDP to Balance Performance and Power Consumption

The LattePanda Mu is a versatile x86 compute module that allows users to adjust the Thermal Design Power (TDP) settings to balance performance with power consumption and thermal output. 

By reducing the TDP, you can lower the energy usage and heat generation. Here's how you can set the TDP to as low as 6W via the BIOS settings.

!!! info "**NOTE** "

    Before making any changes to the BIOS settings, ensure that you have a stable power supply and that you're aware of the potential impacts on performance when reducing the TDP. Lowering the TDP may cause the processor to throttle under heavy loads, which can affect the overall performance of the system.

!!! Warning "TDP-down Limit"

    According to the TDP parameters provided by Intel,<br>
    - For the Intel N100 processor, the TDP must not be lower than 6W.<br> 
    - For the Intel N305 processor, the TDP must not be lower than 9W. <br>
    Otherwise, setting the TDP too low will cause the processor to operate at its minimum frequency, severely impacting performance.


**Path:**

- BIOS Setup --> **`Advanced`** --> **`CPU Configuration`** --> **`Power Limit 1`** --> 6000

- BIOS Setup --> **`Advanced`** --> **`CPU Configuration`** --> **`Power Limit 2`** --> 6000

  (Change the value to **`6000`** to set the TDP to 6W)

  ![](../../assets/images/mu_edition/PL1_PL2.jpg){width="600" }


**Alternative Method:**

You can also find the TDP settings under a different section:

   - Navigate to **`Advanced`** > **`Power & Performance`** > **`CPU - Power Management Control`**.
   - Choose **`View/Configure Turbo Options`** to access TDP settings.

    ![](../../assets/images/mu_edition/View_Configure_Turbo_Options.jpg){width="600" }
    ![](../../assets/images/mu_edition/PL1.jpg){width="600" }

By following these steps, you can effectively adjust the TDP on your LattePanda Mu to find the right balance between performance and power consumption that suits your needs.


## Update BIOS Firmware

To enable your LattePanda Mu to support different functionalities, such as various PCIe and USB lane configurations, it is necessary to flash the appropriate BIOS firmware.

You can update the BIOS firmware in Windows or in a UEFI environment.

!!! Warning "Correct BIOS Firmware"

    - Kindly ensure that you download the **correct version of the BIOS**. Flashing an incorrect BIOS file can result in the LattePanda board being unable to boot.

* Download [**the BIOS file of LattePanda Mu**](https://github.com/LattePandaTeam/LattePanda-Mu/tree/main/Softwares/BIOS).

### In Windows

This method uses FPTW64 to fully update the BIOS firmware in Windows.

* Download [**LattePanda Mu BIOS Flashing Toolkit**](../../assets/drivers/mu_edition/LattePanda Mu BIOS Flashing Toolkit.zip).

* Unzip the `LattePanda Mu BIOS Flashing Toolkit` in Windows, then copy the BIOS firmware (.bin file) into this folder.

    **The whole files should be as shown below.**

    ![](../../assets/images/mu_edition/mubiosfile.png){width="600" }

* Run `UPDATE` as an administrator, then type `YES` to start the update.

    ![](../../assets/images/mu_edition/readytoupdatebios.png){width="600" }

* The BIOS firmware update will begin. This process will take approximately 2 to 3 minutes, please be patient.

    ![](../../assets/images/mu_edition/updatingbios.png){width="600" }

* After the update is complete, please shut down the LattePanda, and unplug the power. Wait for 30 seconds, then plug it back in and power on the LattePanda board.

    ![](../../assets/images/mu_edition/biosupdatecomplete.png){width="600" }

### In UEFI

This method does not depend on an installed operating system or OS-specific flashing tools. It works directly from the UEFI Shell, making it useful when Windows is unavailable or the operating system cannot boot.

!!! note

    Before updating, it is recommended to disconnect any storage devices, such as SSDs, TF cards, or other external storage media. This allows the BIOS to accurately identify the drive containing the BIOS firmware during the update process.

* Format your USB drive to **FAT32** format.

* Extract the BIOS files and copy them to the root directory of the USB flash drive.

    The files on the USB drive should be as shown below.

    ![](../../assets/images/mu_edition/bios_file_in_usb_drive.png){width="600" }

* Insert the USB drive into a USB port on the carrier board, then power on the LattePanda Mu. If you prepared the USB drive on the LattePanda Mu, restart the board.

* Press **++del++** key continuously to enter the BIOS Setup menu.

* **Path: BIOS Setup --> Save & Exit --> Boot Override**. In the Boot Override menu, select the UEFI device.

    ![](../../assets/images/mu_edition/bios_boot_override_menu.webp){width="600" }

* Press **++enter++** to enter the UEFI Shell. Then <span style="color: red ">**do not press any key**</span> and let the countdown finish.

    ![](../../assets/images/mu_edition/efi_shell_menu.webp){width="600" }

* After the countdown, the BIOS firmware update will start automatically.

    ![](../../assets/images/mu_edition/bios_reflash_started.webp){width="600" }

* After about 2 minutes, the green message **`FPT Operation Successful`** will appear on the screen, indicating that the BIOS firmware update is complete.

    ![](../../assets/images/mu_edition/bios_reflash_finished.webp){width="600" }

* Gently press the power button to turn off the LattePanda Mu. Unplug the USB drive and disconnect the power supply. Wait for about 30 seconds, then reconnect the power supply and briefly press the power button to turn on the board. The BIOS update is now complete.

!!! note

    - If you are unable to access the UEFI Shell page, please double-check the formatting settings of your USB drive and ensure that the BIOS files are placed in the root directory.


[**:simple-discord: Join our Discord**](https://discord.gg/k6YPYQgmHt){ .md-button .md-button--primary }