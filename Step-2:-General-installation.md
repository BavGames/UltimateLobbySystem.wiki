## Installation – About

Şimdi kurulumun hakkında uzun uzun bilgi vermek isterdim lakin [UltimateLobbySystem](https://github.com/BavGames/UltimateLobbySystem)'de herşey hazır sadece seçmeniz gerekiyor geri kalan işlemler sizin tasarım yolunuza bağlı sistem moduler ve görsel işlemler tamamen blueprinte açık olduğu için istediğiniz şekilde her türlü lobi tasarımını kurabilirsiniz ama biz örnek projedeki kurulumu anlatalım

## Installation – Main menu (Kullanmak istiyorsanız)

Eğer main menü diye bir haritanız varsa açın yoksa bir tane oluşturun Mainmenu haritasını açıp **World Settings** Bölümünden `BP_MainmenuGameMode`'yi seçin

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/5b086fe4-63ab-4832-8134-2e5349b48dd9" />

BP_MainmenuGameMode ayarları değişmişse eğer aşağıdaki resimdeki gibi olduğundan emin olun

<img width="700" height="299" alt="image" src="https://github.com/user-attachments/assets/4609f685-25cb-44c9-90e7-492848636047" />

Main menu haritasına BP_CustomizedPot actörünü sürükleyin

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/bdc91c05-cd23-4aa7-b30a-fd2b8946e690" />

Bağlanmak için haritanıza BP_LobbyCamerActor sürükleyin bu kadar oyun başlar başlamaz bu kameraya otomatik bağlanacaksınız

<img width="700" height="480" alt="image" src="https://github.com/user-attachments/assets/e13dffe9-a38e-4a82-9b6c-a83e1a2279ab" />

Proje settings Maps & Modes bölümünden oyun ve editör açılışı için Manimenuyü ekleyin

<img width="700" height="345" alt="image" src="https://github.com/user-attachments/assets/27f4e7d3-daf8-4484-a3b3-7f6f5c5810b9" />

## Installation – LobbyMap

Eğer Lobby Map diye bir haritanız varsa açın yoksa bir tane oluşturun sonra `BP_MainPlayerController` blueprint klasını açın 

**Class Defaults -> Current Lobby Level Name** : Buraya lobi haritanızın ismini verin

<img width="700" height="325" alt="image" src="https://github.com/user-attachments/assets/681549c6-6dda-4ea1-a678-ac1d687ebeff" />

Şimdi lobi haritasınızı açın World Settings `BP_LobbyGameMode` seçin

<img width="700" height="324" alt="image" src="https://github.com/user-attachments/assets/5f6ded06-1c77-43f3-96af-e5023296f07b" />

Lobi haritanıza `BP_LobbyPoint` actörlerini ekleyin istediğiniz kadar ekleyebilirsiniz burda limit yok

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/97a744a3-77fe-4948-b4b1-8b1c9752e3fd" />

Şİmdi bir tane `BP_LobbyPoint` actörünü seçip detaylar panelinden **Is Primary Slot** seçeneğini işaretleyin bu lobiyi kuran kişinin bağlanacağı pot olacaktır

<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/fa7bf42c-3a3f-4c2b-86a6-188c2c0864fd" />

`BP_LobbyController`'i açın ve Class Defaults -> Current Lobby Level Name bölümüne Mainmenu haritasının ismini verin

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/591c95c0-ce9d-4f79-a012-af67d4abaf73" />

## Oyun haritasını tanıtma

`WBP_LobbyHud` Widgetini açıp `Start Host Game` fonksiyonunu bulalım ve oyununuzun harita ismi neyse harita ismini oraya yazalım isterseniz bunu oyun içinden lobiyi kuran kişi tarafından seçilebilir harita olarakta ayarlayabilirsiniz

<img width="501" height="247" alt="image" src="https://github.com/user-attachments/assets/36a9add1-d9c0-4863-a36b-d858f58bd3af" />
