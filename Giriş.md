Kendi kodlarını yazanlar bilirler, void loop() döngüsü ne kadar kısa olursa hata ayıklama o kadar kolay olur, kodlama temiz olur. 
Ayrıca defalarca tekrarlanan kod parçalarını fonksiyonlar olarak toparlayıp void loop() dışına atıp ihtiyaç oldukça kullanmak daha tasarruflu kod yazmayı getirir. 
Bu fonksiyonlar her ne kadar void loop() dışına atılsa da kodun içindedirler ve kod uzadıkça uzar. Bunun için er yada geç fonksiyonları asıl kod harici bir dosyaya kayıt edip #include ile eklemek çoğumuzun yaptığı şeydir. 
Bazen olur ki aynı fonksiyonu yine defalarca kullanmak, ve her seferinde farklı parametreler ile çalıştırmak gerekebilir. Fonksiyonları bu şekilde çalıştırabilmek için şekilden şekile gireriz , hata oranları yine artar. 
Şimdi profesyonel olma ve kendi kütüphanemizi oluşturmanın vakti gelmiştir. 

Dilimin döndüğünce, bir acemi ne kadar profesyonel olabilirse o kadar size kendi kütüphanenizi oluşturmayı anlatmaya çalışacağım. 

Kütüphaneyi oluşturmak için normal kod yazdığımız .ino ile biten dosya yanına .h ve .cpp ile biten iki dosya oluşturmalıyız. Bunun için en sağda yukarıda Serial Monitör'ü başlattığımız yerin hemen altındaki aşağı gösteren tırnak işareti ile iki yeni sekme oluşturup isim veriyoruz. Bu iki dosya da aynı isme sahip olmalılar. Biz isim verip sekmeyi oluşturunca Arduino IDE .ino dosyası yanına iki dosya daha açmış olacak. 
![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/create%20myLibrary-1.jpg) 

![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/create%20myLibrary-2.jpg)
