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




