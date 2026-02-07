## Steam Integration

This guide covers setting up Steam integration for your Basic Multiplayer project, including configuring the engine settings and installing the required plugins.

Locate DefaultEngine.ini
Find your project's `DefaultEngine.ini` file in your project's **Config** folder.

<img width="620" height="297" alt="image" src="https://github.com/user-attachments/assets/c1fc4b14-c57f-49d3-a8c1-6d9020919372" />

### Add Steam Configuration
Copy and paste the following configuration into your `DefaultEngine.ini` file:

[DefaultEngine.ini.txt](https://github.com/user-attachments/files/25154106/DefaultEngine.ini.txt)


<img width="620" height="321" alt="image" src="https://github.com/user-attachments/assets/42496474-fb29-4b33-818d-c1989b144e51" />

## Download Advanced Sessions Plugin
Download the **Advanced Sessions** plugin from [vreue4.com](https://vreue4.com/advanced-sessions-binaries).

## Install the Plugin
Create a **Plugins** folder in your project directory if one doesn't exist.

<img width="620" height="380" alt="image" src="https://github.com/user-attachments/assets/6ef7805c-f0d0-42bf-b977-24cb18b54668" />

Extract and place both downloaded plugin folders into the newly created **Plugins** folder.

<img width="620" height="246" alt="image" src="https://github.com/user-attachments/assets/7585bd44-e499-4368-b01a-62fd7bdd2f72" />

## Verify Plugin Installation
Open your project and navigate to **Edit > Plugins** to confirm the plugins are successfully installed and enabled.

<img width="620" height="225" alt="image" src="https://github.com/user-attachments/assets/bfefe3fa-dfd2-47c0-9eda-538e6db31241" />

``****BPI_LobbySystem****`` | Modify the function library values to match the steam's

<img width="885" height="304" alt="Ekran görüntüsü 2026-02-01 055931" src="https://github.com/user-attachments/assets/94c37b9c-15de-479a-998d-9994994d916a" />


## NOTE:
Steam must be running on your computer for the integration to work. The App ID 480 is Valve's test application - replace it with your own App ID for production.
