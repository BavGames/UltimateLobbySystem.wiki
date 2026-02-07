## Lobby Pot ‐ Settings

For the Lobby Pot, we need to create a dedicated **Animation Blueprint**.
This Animation Blueprint should be used **only for the Lobby Pot character**.

Right-click your character’s **Skeletal Mesh**, then under the **Create** section, create a new **Animation Blueprint**.

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/ac51d6ee-16e6-4759-a5f1-30af60b661cf" />

Open the Animation Blueprint you created and connect the **Default Slot** and the **Idle** animation.

<img width="700" height="372" alt="image" src="https://github.com/user-attachments/assets/21258f13-36ad-4ed5-8f75-2e9c89267cad" />

Now open the `BP_LobbyPoint` actor, select **CharacterMesh**, and assign the Animation Blueprint you created.

<img width="700" height="370" alt="image" src="https://github.com/user-attachments/assets/8b60be58-8625-47ff-adbb-9f4722075219" />

---

## Lobby Pot ‐ Customization

Before working on customization settings, we need to configure the default values first.
Open the structure named `STR_Customized`.

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/02131dc5-0d6a-43be-af87-1bc701afb593" />

After opening `STR_Customized`, you can add as many variables as you want.

Once you have added your customization variables, set their default values from the **Default Values** section.

<img width="700" height="422" alt="image" src="https://github.com/user-attachments/assets/89ce2dec-abfd-433b-acd6-6c8173b197fc" />

If you add new variables to `STR_Customized`, you must also open the `WBP_CharacterCustomization` widget and add the new customization options there as well.

However, if your customization system only includes **Mesh** and **Color**, then no changes are required inside `WBP_CharacterCustomization`.

Finally, you can open the **Main Menu** map and test the system.

---