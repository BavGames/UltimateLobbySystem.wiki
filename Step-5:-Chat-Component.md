Chat Component sadece lobiye özel hazırlanmış bir sistem değildir oyun içindede kullanılabilir pool sistemi sayesinde oldukça performanslıdır yeni mesaj geldikçe widget create etmez ve her zaman pooldan yeni mesaj widgeti çeker 

Widget componenti `Player Controller`inize ekleyin 

<img width="750" height="249" alt="image" src="https://github.com/user-attachments/assets/cc08f2d0-9038-4c8c-a031-b0869d93caed" />

Player controllerinize `BPI_LobbyPlayerController` interfacesini ekleyin 

<img width="750" height="133" alt="image" src="https://github.com/user-attachments/assets/5343bb61-3f11-4de4-8347-4a76684ca148" />

BPI Get Chat Component fonksiyonuna chat componenti bağlayın

<img width="750" height="229" alt="image" src="https://github.com/user-attachments/assets/45a5f68d-ec50-45e5-99c3-09d77f80fec7" />

Oyunuzun widgetini açın ve WBP_LobbyChat widgetini canvas paneline ekleyin

<img width="750" height="328" alt="image" src="https://github.com/user-attachments/assets/eddf5aaf-30ec-4d02-8b36-18612318d1d1" />

Şİmdi event graph paneline gidip bir event ekleyin ismi Focus caht bu focus chat eventine WBP_LobbyChat widgetine ait focus chat fonksiyonunu bağlayın

<img width="750" height="313" alt="image" src="https://github.com/user-attachments/assets/d2925d43-cb4b-43ba-9e2b-ae3e2dd639cf" />

şimdi huda eklediğimiz focus chat eventini nerden çağırırsanız çağırın mesajlaşma sistemini başlatacaktır

örneğin player controllerden tetikleyelim 

<img width="750" height="230" alt="image" src="https://github.com/user-attachments/assets/4fd61bc6-755e-43f6-9aca-24accca2825d" />

