Camera Settings macros are not enabled by default. To enable them:

- Go to your **Mainsail** Web interface then click on `MACHINE` tab.

- Then, open the **`printer.cfg`** file and remove the first **`#`** symbol at the following line:

    ```
    #[include camera_settings.cfg] # Remove comment to use macros to control camera settings
    ```

- Click on **`SAVE & RESTART`** at the top right to save the file.