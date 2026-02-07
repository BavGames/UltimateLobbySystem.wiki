### Character ‐ Settings

Şimdi oyun haritasında karakterinizin ayarlarını save dosyasından yükleme işleminin nasıl yapıldığını anlatacaz 

Aşağıdaki blueprint kodlarını sırayla indirip içindeki kodları karakterinizin blueprint klasına yapıştırın

[ResetMaterials.txt](https://github.com/user-attachments/files/25153762/ResetMaterials.txt)

[ApplyCustomization.txt](https://github.com/user-attachments/files/25153764/ApplyCustomization.txt)

Server Load kodlarını Event Graph paneline begin playın eventinin altına yapıştırın

[Server_Load.txt](https://github.com/user-attachments/files/25153780/Server_Load.txt)

**Customization Data** değişkenine sağ tıklayıp `Create Variable` diyin

<img width="735" height="409" alt="image" src="https://github.com/user-attachments/assets/688b4d4d-b206-4388-89fb-fd02c6c4e95b" />

Şimdi LoadCustomization fonksiyonunu yükleyin

[LoadCustomization.txt](https://github.com/user-attachments/files/25153798/LoadCustomization.txt)


LoadCustomization fonksionunu ekledikten sonra **Customization Data** değişkenini RepNotify olarak değiştirin

<img width="735" height="500" alt="image" src="https://github.com/user-attachments/assets/ed53fe32-1eb6-45cf-af55-d894a0fc8cd8" />

**Customization Data** değişkenini RepNotify olarak ayarladığında `OnRep_Customization Data` diye bir fonksiyon eklenecektir bu fonksiyonu açıp **ApplyCustomization** fonksiyonunu buraya bağlayalım

<img width="735" height="275" alt="image" src="https://github.com/user-attachments/assets/f1ad0bcd-c893-42d5-b6b1-61587126303f" />

Şimdi begin playde `LoadCustomization` fonksiyonunu bağlayalım

<img width="735" height="217" alt="image" src="https://github.com/user-attachments/assets/2d699f42-4be9-4e60-988a-3c24a3caa8e4" />
