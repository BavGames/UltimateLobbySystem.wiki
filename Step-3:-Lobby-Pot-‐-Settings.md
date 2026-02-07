## Lobby Pot ‐ Settings

Lobi pot için bir animasyon blueprint hazırlamamız gerekiyor bu animasyon blueprint sadece lobi pota özel olmalı
Karakterinizin skeletal meshine sağ tıklayıp create bölümünden Animasyon blueprint oluşturalım

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/ac51d6ee-16e6-4759-a5f1-30af60b661cf" />


<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/056f4e1c-7b67-42af-bc8c-cca90534bd85" />

## Lobby Pot ‐ Customization

Customization ayarları için ilk önce default ayarları yapalım `STR_Customized` isimli structureyi açalım

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/02131dc5-0d6a-43be-af87-1bc701afb593" />

STR_Customized açtıktan sonra buraya istediğimiz kadar veri ekleyebilirsiniz 

Verilerimizi ekledikten sonra **Default Values** kısmından default verileri seçin

<img width="700" height="422" alt="image" src="https://github.com/user-attachments/assets/89ce2dec-abfd-433b-acd6-6c8173b197fc" />

Eğer `STR_Customized` yeni değişkenler eklediyseniz bu değişkenleri değiştirmek için `WBP_CharacterCustomization` widgetini açıp orayada yeni değişikleri eklemeniz gerekmektedir eğer sadece mesh ve color varsa `WBP_CharacterCustomization` widgetinde bir değişiklik yapmanıza gerek yok 

Şimdi Main menü haritasını açıp test edebilirsiniz
