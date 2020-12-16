Kendi kodlarını yazanlar bilirler, void loop() döngüsü ne kadar kısa olursa hata ayıklama o kadar kolay olur, kodlama temiz olur. 
Ayrıca defalarca tekrarlanan kod parçalarını fonksiyonlar olarak toparlayıp void loop() dışına atıp ihtiyaç oldukça kullanmak daha tasarruflu kod yazmayı getirir. 
Bu fonksiyonlar her ne kadar void loop() dışına atılsa da kodun içindedirler ve kod uzadıkça uzar. Bunun için er yada geç fonksiyonları asıl kod harici bir dosyaya kayıt edip #include ile eklemek çoğumuzun yaptığı şeydir. 
Bazen olur ki aynı fonksiyonu yine defalarca kullanmak, ve her seferinde farklı parametreler ile çalıştırmak gerekebilir. Fonksiyonları bu şekilde çalıştırabilmek için şekilden şekile gireriz , hata oranları yine artar. 
Şimdi profesyonel olma ve kendi kütüphanemizi oluşturmanın vakti gelmiştir. 

Dilimin döndüğünce, bir acemi ne kadar profesyonel olabilirse o kadar size kendi kütüphanenizi oluşturmayı anlatmaya çalışacağım. 

Kütüphaneyi oluşturmak için normal kod yazdığımız .ino ile biten dosya yanına .h ve .cpp ile biten iki dosya oluşturmalıyız. Bunun için en sağda yukarıda Serial Monitör'ü başlattığımız yerin hemen altındaki aşağı gösteren tırnak işareti ile iki yeni sekme oluşturup isim veriyoruz. Bu iki dosya da aynı isme sahip olmalılar. Biz isim verip sekmeyi oluşturunca Arduino IDE .ino dosyası yanına iki dosya daha açmış olacak. 
![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/create%20myLibrary-1.jpg) 

![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/create%20myLibrary-2.jpg)

.ino dosyası her ne kadar kütüphane oluşturmak için gerekli olmasa da anında denemk için biz bu 3 dosyayı kullanacağız. 
Kütüphanemize ilk önce bir isim beğenelim. Ben myLibrary die adlandırdım. Siz hangi ismi tercih ediyorsanız onu kullanabilirsiniz. Örneğin oluşturduğunuz kütüphanenizde sadece motor sürücü fonksiyonlar olacaksa motor.h ve motor.cpp diyebilirsiniz. 
Kütüphanenizi oluştururken Object üzeri instance oluşturacak şekilde yola devam ederseniz kütüphanelerin bir güzel yönünü daha kullanmış olacaksınız. Ben oluşturacağım kütüphanede bu örneği göstereceğim. Bunun için .cpp dosyasına ihtiyaç duyduk. 
Oluşturduğumuz kütüphanede ilk olarak bir HCSR04 Ultrasonic sensör ile mesafe ölçme yöntemini geliştireceğiz. 
Normalde bu sensör ile mesafe ölçmek için öyle ahım şahım bir koda ihtiyaç yok. Ama biz kodu biraz geliştirip sadece bir ölçüm yaptırmayıp çoklu ölçümlerin ortalamasını alacak şekilde tasarlıyacağız. Ve void loop() içerisinde sadece 
mesafe1 = USS1.distance(Trigger1,Echo1,m1); 
satırı ile birden çok ölçümün ortalamasını elde etmiş olacağız. 
Evet ne dedik ? Ultrasonic Sensör kullanacağız dedik , Trigger ve Echo pinleri kullanacağız bir de kaç ölçüm yapıp ortalamasını alacağımızı parametre olarak ileteceğiz dedik. Ayrıca ölçüm yaptıktan sonra fonksiyonumuz mesafeyi cm olarak hesaplayacak ve bir değişkende kayıt edecek şekilde geri verecek. 
Öyleyse kullanacağımız fonksiyon void() tipi değil int/fload/double gibi değişken tipi olacak. 
Bunların hepsini kütüphane dosyamızın içine yazıyoruz. Ama fonksiyon eklemiyoruz. dosya bir .h dosyası yani Header dosyası. Buraya sadece oluşturacağımız Object'in kabuğunu ekliyoruz. 
![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/myLibrary%20h.jpg)

Kabuğu oluşturduktan sonra myLibrary.cpp dosyamıza geçiyoruz ve Burada ilk Objectimizi ekliyoruz. Fotoğrafta gördüğünüz üzere burada detayına girmeyeceğim birsürü satır ekliyoruz. Sizin bu şemayı kullanırken dikkat etmeniz gereken şeyler şunlar: 
Örnek kodda HCSR04::HCSR04 yazan yerde siz istediğiniz ismi kullanabilirsiniz. Daha sonra .ino dosyamızda kendi kodumuzu yazarken bu ismi kullanarak Object'imizin yeni bir instance'isini oluşturacağız. Peşi sıra parantez içerisinde kullanacağımız parametreleri ekleyeceğiz. Parametre kullanılmayacaksa parantez içi boş kalabilir. 
sonra parametre olarak ilettiğimiz değişken isimlerini tanımlayacağız. Eğer Arduino pinlerini Analog girişi kullanacaksak hepsini Setup() içinde nasıl tanımlıyorsak burada tanımlayacağız. 
Sonra oluşturduğumuz bu Object için yeni bir foknsiyon ekleyeceğiz. Tekrarlayalım, bu fonksiyon işlem yapıp bize bir veri geri dönüşümünde bulunacağı için void() olarak değil bir değişken olarak tanımlanmıştır int HCSR04::distance(m);
Burada m , kaç ölçüm yapılıp ortalaması alıncaksa iletilen parametredir. 
sonra normal olarak kodumuzu ekliyoruz ve en sonunda diyoruz ki elde ettiğin veri ile çağrıldığın yere geri dön (return)

![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/myLibrary%20cpp.jpg)

.h ve .cpp dosyalarımı şu anda .ino dosyası ile aynı yerde olduklarından #include yaparken çift tırnak kullanıyoruz. "myLibrary.h"
Bu iki dosyayı daha sonra kütüphaneler dosyasına aktardığımızda #include <myLibrary.h> olarak eklemeliyiz. 


Kütüphanemizde ilk Object'imizi HCSR04 ve onun fonksiyonu olan Metodumuzu distance() oluşturduk. Peki bunu .ino dosyamızda normal kodumuzu kullanırken nasıl kullnacağız ? 
Yapmak istediğimiz şu : HCSR04 sensörü ile m kez mesafe ölçüp ortalamasını bir değişkende saklayıp serial monitörde göstermek. 

Normal kodumuzu yazıyoruz , hangi pinleri kullanmak istiyorsak tanımlıyoruz, kullanacağımız değişkenleri de tanımlıyoruz. 
burada değişmeyecek Trigger ve Echo pinlerini tanımlamasak ta olur. Direkt parametre olarak rakam olarak iletsek te olur ama kodun okunaklı olması için #define ile tanımlamakta hiç bir sakınca yoktur. 
Bu giriş işlemlerini yaptıktan sonra oluşturduğumuz kütüphanemizin en güzel tarafına geliyoruz. 
Eğer Projemizde sadece 1 tane HCSR04 varsa kodumuzu 1 kez yazıp mesafeyi okutacaktık. Peki Kendi başına hareket eden bir araba için 4 adet sensör kullansaydık ? Aynı kodu 4 kez copy paste edecektik yada bir fonksiyona kayıt edip çeşitli değişkenlerle çağırma falan derken kod yine yılan kuyruğu gibi uzayacaktı. 
Oysa şimdi HCSR04 ile (bu ismi kendimiz belirleyebileceğimizi belirtmiştik) Object'imizin yeni bir instance'isini oluşturuyoruz. 
Yani copy paste yapmadan copy paste yapıyoruz (kütüphaneye link veriyoruz) 
HCSR04 USS1(Trigger1,Echo1,m1); yerine
HCSR04 USS1(2,3,25), yazsakta olurdu ,
bir sensör kodumuzun bir instance'sini oluşturduktan sonra 
void loop() kısmında bu Object'in Metoduna yani fonksiyonuna bir çağrı yapıyoruz.
USS1.distance(m1); 
önüne eklediğimiz distance = ile bu fonksiyonun hesaplanmış sonucunu distance değişkeninde saklıyoruz. Siz burada mesafe = USS1.distance(45) gibi farklı şekilde de kullanabilirsiniz. 

![](https://github.com/Seelenkind/myLibrary/blob/main/resimler/myLibrary%20ino.jpg)

USS1 isim olarak hoşunuza gitmedi mi ? 
HCSR04 Ultrasonic1(2,3,10) gibi bir şekilde farklı bir isim verip 
void loop() kısmında mesafe = Ultrasonic.distance(33); olark ta değiştirebilirsiniz 
Peki 4 adet sensörümüz var. Nasıl yapacağız ? Pin sayısı yeterli ise 
HCSR04 USS1(2,3,15); 
HCSR04 USS2(4,5,22); 
HCSR04 USS3(6,7,33); 
HCSR04 USS4(8,9,12); 
yazarak 4 adet Object oluşturacağız ve bunların fonksiyonuna(metoduna) 
on = USS1.distance(15);
arka = USS2.distance(22);
sol = USS3.distance(33);
sag = USS4.distance(12);

ile ulaşacağız. 

Peki kütüphanede sadece bir tane Class / Object mi olabilir ? 
Siz .h ve .cpp dosyalarındaki şemayı yukarıdan aşağıya kopyeleyip farklı bir proje için kullnacağınız bir Class / Object ekleyebilirsiniz.
Eklediğiniz Object'e birden çok fonksiyon / metod ekleyip xxx.yyy(parametre) olarak çağırabilirsiniz. Hepsini oluşturduğunuz myLibrary.h yada farklı bir isimle oluşturduğnuz kütüphaneye ekleyerek. 

örnek kod ve kütüphane kod kısmında 
[myLibrary](https://github.com/Seelenkind/myLibrary)




