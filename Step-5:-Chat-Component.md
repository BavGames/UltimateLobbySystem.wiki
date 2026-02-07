## Chat Component Setup

The **Chat Component** is not a system designed only for the lobby. It can also be used **in-game**.
Thanks to its **pooling system**, it is highly performant: it does **not create a new widget for every incoming message**, and instead always reuses a message widget from the pool.

---

### 1) Add the Chat Component to the Player Controller

Add the Chat Component to your **Player Controller**.

<img width="750" height="249" alt="image" src="https://github.com/user-attachments/assets/cc08f2d0-9038-4c8c-a031-b0869d93caed" />

---

### 2) Add the Interface to the Player Controller

Add the `BPI_LobbyPlayerController` interface to your Player Controller.

<img width="750" height="133" alt="image" src="https://github.com/user-attachments/assets/5343bb61-3f11-4de4-8347-4a76684ca148" />

---

### 3) Assign the Chat Component to the Interface Function

Inside the interface implementation, connect your Chat Component to the `BPI Get Chat Component` function.

<img width="750" height="229" alt="image" src="https://github.com/user-attachments/assets/45a5f68d-ec50-45e5-99c3-09d77f80fec7" />

---

### 4) Add the Chat Widget to Your Game UI

Open your game’s main UI widget and add the `WBP_LobbyChat` widget to the **Canvas Panel**.

<img width="750" height="328" alt="image" src="https://github.com/user-attachments/assets/eddf5aaf-30ec-4d02-8b36-18612318d1d1" />

---

### 5) Create a Focus Chat Event

Now go to the **Event Graph** and create a new custom event called `Focus Chat`.
Then connect it to the `Focus Chat` function of the `WBP_LobbyChat` widget.

<img width="750" height="313" alt="image" src="https://github.com/user-attachments/assets/d2925d43-cb4b-43ba-9e2b-ae3e2dd639cf" />

---

### 6) Trigger the Chat System

Wherever you call the `Focus Chat` event from your HUD, it will automatically initialize and start the chat system.

For example, you can trigger it directly from the Player Controller:

<img width="750" height="230" alt="image" src="https://github.com/user-attachments/assets/4fd61bc6-755e-43f6-9aca-24accca2825d" />

---