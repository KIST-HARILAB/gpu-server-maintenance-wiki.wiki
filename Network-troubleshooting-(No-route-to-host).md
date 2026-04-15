If you experience network issues and have confirmed it is not a physical connection problem (e.g., by **retightening the screws on the LAN port**), follow these steps:

1. Open **Settings** and go to the **Network** menu.

2. If you see the message "Network manager needs to be running," open your terminal and execute the following command:

    ```Bash
    sudo systemctl restart NetworkManager
    ```

3. Check the **Network** menu again. If only the VPN section is visible, run the following commands:

    ```Bash
    sudo touch /etc/NetworkManager/conf.d/10-globally-managed-devices.conf
    sudo systemctl restart NetworkManager
    ```

4. Finally, return to the **Network** menu to reconfigure your network settings, such as your IP address.