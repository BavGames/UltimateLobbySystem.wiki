## Setup

> **Ultimate Lobby System** is designed to work out of the box with minimal setup.
> Most required systems and core functionality are already included inside the plugin/project, so getting started is quick and straightforward.
>
> To use the system correctly, you mainly need to **enable the plugin**, **configure a few required assets/settings**, and optionally adjust the lobby configuration to match your project needs.
>
> This page provides a step-by-step guide to help you set up and use the Ultimate Lobby System in your own Unreal Engine project.

The remaining setup depends entirely on your own UI and design workflow. Since the system is **modular** and all visual logic is fully exposed through **Blueprints**, you can build any type of lobby design you want.

However, in this documentation, we will explain the setup used in the example project.

---

## Setup – Main Menu (Optional)

If you already have a Main Menu map, open it. Otherwise, create a new one.

Open the `Mainmenu` map and, from the **World Settings** panel, select `BP_MainmenuGameMode`.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/5b086fe4-63ab-4832-8134-2e5349b48dd9" />

If the `BP_MainmenuGameMode` settings were changed, make sure they match the configuration shown in the image below:

<img width="700" height="299" alt="image" src="https://github.com/user-attachments/assets/4609f685-25cb-44c9-90e7-492848636047" />

Drag and drop the `BP_CustomizedPot` actor into your Main Menu map.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/bdc91c05-cd23-4aa7-b30a-fd2b8946e690" />

To automatically connect the player to a camera, drag `BP_LobbyCamerActor` into your map.
Once the game starts, the player will automatically switch to this camera.

<img width="700" height="480" alt="image" src="https://github.com/user-attachments/assets/e13dffe9-a38e-4a82-9b6c-a83e1a2279ab" />

In **Project Settings → Maps & Modes**, set your Main Menu map as the default startup map for both the editor and the packaged game.

<img width="700" height="345" alt="image" src="https://github.com/user-attachments/assets/27f4e7d3-daf8-4484-a3b3-7f6f5c5810b9" />

---

## Setup – Lobby Map

If you already have a Lobby Map, open it. Otherwise, create a new one.

Then open the `BP_MainPlayerController` Blueprint class.

Under **Class Defaults → Current Lobby Level Name**, enter the name of your Lobby map.

<img width="700" height="325" alt="image" src="https://github.com/user-attachments/assets/681549c6-6dda-4ea1-a678-ac1d687ebeff" />

Now open your Lobby map and select `BP_LobbyGameMode` in the **World Settings** panel.

<img width="700" height="324" alt="image" src="https://github.com/user-attachments/assets/5f6ded06-1c77-43f3-96af-e5023296f07b" />

Add `BP_LobbyPoint` actors into your Lobby map.
You can add as many as you want—there is no limit.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/97a744a3-77fe-4948-b4b1-8b1c9752e3fd" />

Now select one `BP_LobbyPoint` actor and enable **Is Primary Slot** from the Details panel.
This slot will be used for the player who creates/hosts the lobby.

<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/fa7bf42c-3a3f-4c2b-86a6-188c2c0864fd" />

Open `BP_LobbyController` and set the **Class Defaults → Current Lobby Level Name** to your Main Menu map name.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/591c95c0-ce9d-4f79-a012-af67d4abaf73" />

---

## Registering Your Game Map

Open the `WBP_LobbyHud` widget and locate the `Start Host Game` function.
Then, enter your game map name in the specified field.

Optionally, you can also make this selectable by the lobby host from inside the game UI.

<img width="501" height="247" alt="image" src="https://github.com/user-attachments/assets/36a9add1-d9c0-4863-a36b-d858f58bd3af" />

---