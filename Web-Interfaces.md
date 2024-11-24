By default, **Mainsail** is installed on port 80. You can also install **Fluidd**.

| Mainsail |
| :---------: |
| <img width="1000" src="https://github.com/user-attachments/assets/22d7a89a-0565-42ea-94a0-5ed454a39f4d"> |

| Fluidd |
| :---------: |
| <img width="1000" src="https://github.com/user-attachments/assets/5ffd08bd-aeb9-4ebf-8cd2-9f6661886de2"> |

- **You have two possibilities:**

  -	Keep Mainsail and install Fluidd on port 81
  -	Remove Mainsail and install Fluidd on port 80

-	Connect to printer over SSH.

-	Start **Kiauh** by entering this command: 

    ```
    ./kiauh/kiauh.sh
    ```

    <img width="450" src="https://github.com/user-attachments/assets/8460ccae-e19a-4fcd-b124-b59d2791988c">

 
-	**To keep Mainsail and install Fluidd on port 81:**

    -	Enter **`1`** for Install menu → **`4`** for Fluidd → Enter **`81`** for port number → Enter **`N`** to not install the recommended macros

    You can access to **Mainsail** with `http://xxx.xxx.xx.xxx/` (replacing **xxx.xxx.xxx.xxx** by your local IP address).<br>
    You can access to **Fluidd** with `http://xxx.xxx.xx.xxx:81/` (replacing **xxx.xxx.xxx.xxx** by your local IP address).

-	**To remove Mainsail and install Fluidd on port 80:**

    -	Enter **`3`** for Remove menu → **`3`** for Mainsail → **`B`** to go back → **`1`** for Install menu → **`4`** for Fluidd → Enter **`N`** to not install the recommended macros

    You can access to **Fluidd** with `http://xxx.xxx.xx.xxx/` (replacing **xxx.xxx.xxx.xxx** by your local IP address).