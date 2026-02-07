## Character ‐ Settings

In this section, we will explain how to load your character’s settings from a **Save File** inside the game map.

Download the Blueprint code files below in order, then copy and paste their contents into your Character Blueprint class.

* [ResetMaterials.txt](https://github.com/user-attachments/files/25153762/ResetMaterials.txt)
* [ApplyCustomization.txt](https://github.com/user-attachments/files/25153764/ApplyCustomization.txt)

---

### Server Load Setup

Paste the **Server Load** Blueprint nodes into the **Event Graph**, directly under the **Begin Play** event.

* [Server_Load.txt](https://github.com/user-attachments/files/25153780/Server_Load.txt)

---

### Create the Customization Data Variable

Right-click on the **Customization Data** pin and select `Create Variable`.

<img width="735" height="409" alt="image" src="https://github.com/user-attachments/assets/688b4d4d-b206-4388-89fb-fd02c6c4e95b" />

---

### Add the LoadCustomization Function

Now import/add the `LoadCustomization` function.

* [LoadCustomization.txt](https://github.com/user-attachments/files/25153798/LoadCustomization.txt)

After adding the function, change the **Customization Data** variable to **RepNotify**.

<img width="735" height="500" alt="image" src="https://github.com/user-attachments/assets/ed53fe32-1eb6-45cf-af55-d894a0fc8cd8" />

---

### Setup OnRep Function

Once you set **Customization Data** to RepNotify, Unreal Engine will automatically create a function named:

`OnRep_Customization Data`

Open this function and connect the **ApplyCustomization** function inside it.

<img width="735" height="275" alt="image" src="https://github.com/user-attachments/assets/f1ad0bcd-c893-42d5-b6b1-61587126303f" />

---

### Call LoadCustomization on Begin Play

Finally, call the `LoadCustomization` function inside **Begin Play**.

<img width="735" height="217" alt="image" src="https://github.com/user-attachments/assets/2d699f42-4be9-4e60-988a-3c24a3caa8e4" />

---