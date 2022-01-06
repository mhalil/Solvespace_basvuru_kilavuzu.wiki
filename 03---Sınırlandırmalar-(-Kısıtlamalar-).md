![](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/10%20S%C4%B1n%C4%B1rland%C4%B1r%20-%20K%C4%B1s%C4%B1tla.png)

## Genel
Bir kısıtlama oluşturmak için önce sınırlandırılacak geometriyi seçin. Örneğin, iki nokta arasındaki mesafeyi sınırlandırırken, önce bu iki noktayı seçin. Ardından Sınırlandır menüsünden uygun kısıtlamayı seçin.
	Neyin seçildiğine bağlı olarak, aynı menü seçeneği farklı kısıtlamalar oluşturabilir. Örneğin, Mesafe / Çap menü seçeneği, bir daire seçilirse bir çap kısıtlaması oluşturur, ancak bir çizgi parçası seçilirse bir uzunluk kısıtlaması oluşturur. Seçilen öğeler, uygulanmak istenen kısıtlamaya karşılık gelmiyorsa (yanlış ya da hatalı seçim ya da kısıtlama seçeneği seçilmişse), SolveSpace bir hata mesajı görüntüler ve mesajda mevcut kısıtlamaların (neleri kapsadığına dair) bir listesi sunar.
Çoğu kısıtlama, hem 3B hem de öngörülen biçimde mevcuttur. Bir çalışma düzlemi etkinse, kısıtlama, geometrinin o çalışma düzlemine izdüşümüne uygulanır. Hiçbir çalışma düzlemi aktif değilse, bu durumda kısıtlama, boş alandaki (çizim uzayındaki) gerçek geometriye uygulanır. 
Örneğin, aşağıda gösterilen çizgiyi göz önünde bulundurun: 

![Sınırlandır / Kısıtla](https://raw.githubusercontent.com/mhalil/Solvespace_basvuru_kilavuzu/main/grafikler/10%20Sinirla.png)

Çizginin uzunluğu iki farklı şekilde sınırlandırılmıştır. 50mm’lik  üst sınırlama, çizginin gerçek uzunluğunu belirtir. 40mm’lik alt kısıtlama, çizginin XY düzlemine olan izdüşümünün uzunluğunu belirtir. (XY düzlemi sarı renkle vurgulanmıştır.) Noktalı mor çizgiler, çizgi parçasının öngörülen uç noktalarının konumlarını (izdüşüm doğrularını) belirtmek için çizilir.
Normal çalışmada, kullanıcı bir çalışma düzlemini etkinleştirir (veya örneğin bir "`Yeni Çalışma Düzleminde Çizim Yap`" grubu oluşturularak bir çalışma düzlemi otomatik olarak etkinleştirilir). Kullanıcı daha sonra bir öğe, örneğin bir çizgi çizer. Bir çalışma düzlemi aktif olduğundan, çizgi o çalışma düzleminde oluşturulur. Kullanıcı daha sonra örneğin uzunluğunu belirterek bu çizgiyi sınırlandırır. Çalışma düzlemi hâlâ aktif olduğundan, kısıtlama aslında çizgi parçasının çalışma düzlemine izdüşümü için geçerlidir.
Bu durumda, öngörülen mesafe 3B mesafeye eşdeğerdir. Çizgi parçası çalışma düzleminde bulunuyorsa, o çizgi parçasının çalışma düzlemine izdüşümü sadece o çizgi parçası olur. (Yani çalışma düzlemi içerisinde yapılan çizim öğeleri, aslında çalışılan düzlemin izdüşümüdür.) Bu, bir çalışma düzleminde çizim yaparken bunların çoğunun göz ardı edilebileceği anlamına gelir.
Yine de, öngörülen kısıtlamaları daha karmaşık şekillerde kullanmak mümkündür. Örneğin, kullanıcı çalışma düzlemi A'da bir çizgi parçası oluşturabilir ve projeksiyonunu çalışma düzlemi B'ye sınırlayabilir.
Kısıtlamalar eskiz üzerinde mor renkle oluşturulmuştur. Bir kısıtlamanın kendisiyle ilişkili bir etiketi varsa (örneğin mesafe veya açı), bu etiket fare ile sürüklenerek yeniden konumlandırılabilir. Boyutu değiştirmek için, etikete çift tıklayın; ekranda yeni değerin girilebileceği bir metin kutusu belirecektir. Değişikliği uygulamak için `Enter`'a, iptal etmek için `ESC`'ye basın.

## Otomatik Kısıtlamalar
Yapılandırma ekranında "**enable automatic line constraints** (otomatik çizgi kısıtlamalarını etkinleştir)" etiketli bir seçenek vardır. Bu seçenek işaretliyse ve çizilen  çizgi neredeyse yataysa, çizginin ortasında yatay ve dikey bir kısıtlama (H harfi) belirecek ve çizginin ikinci noktasının yerine tıklandığında kısıtlama  uygulanacaktır. Benzer şekilde, neredeyse dikey bir çizgi çizildiğinde, otomatik olarak bir "V" kısıtlaması görünecektir. Doğru, yatay veya dikeye yeterince yakın değilse, herhangi bir kısıtlama eklenmez. Çizim yaparken `CTRL` tuşunu basılı tutmak da bu özelliği devre dışı bırakacaktır.

![Otomatik Çizgi Kısıtlaması](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/11%20Otomatik%20sinirla.png)

Otomatik kısıtlama fazlaysa veya çizimin aşırı sınırlandırılmasına neden olacaksa, çizgi yerleştirme sırasında kısıtlama harfi gösterilse bile oluşturulmaz. Benzer şekilde, çizimi aşırı sınırlayacak bir mesafe veya çap kısıtlaması eklenirse, bu kısıtlama bir referans (REF) olarak oluşturulacaktır. (Örneğin dikdörtgenin kısa kenarlarından biri ölçülendirilip kısıtlandıktan sonra, diğer kısa kenar da ölçülendirilmek istenildiğinde, bu ölçü REF etiketi ile gösterilecektir. Bu ölçü değiştirilemez, değiştirilmesine imkan verilmiyor anlamı çıkar.)
Yapılandırma ekranındaki diğer bir seçenek de "**edit newly added dimensions**  (yeni eklenen boyutları düzenle)" seçeneğidir. Bu seçenek etkinleştirildiğinde, yeni bir Mesafe, Uzunluk Oranı veya Uzunluk Farkı kısıtlaması eklendiğinde, belirli bir değerin girilebilmesi için giriş kutusu otomatik olarak görünür. Seçenek kapalıyken, kullanıcının kısıtlamayı oluşturması ve ardından değeri düzenlemek için üzerine çift tıklaması gerekir ki, bu neredeyse her zaman yapmak istediğimiz şeydir.

![Yeni Eklenen Boyutları Düzenle](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/12%20Eklenen%20boyutu%20duzenle.png)

## Çözümlenememe (Çözüm Başarısızlığı) 
Bazı durumlarda, çözücü başarısız olur. Bunun nedeni genellikle belirtilen kısıtlamaların tutarsız veya gereksiz olmasıdır. Örneğin, iç açıları 30, 50 ve 90 derece olan bir üçgen tutarsızdır - açıların toplamı 180 değildir, bu nedenle üçgen asla birleştirilemez. Bu bir hatadır.
İç açıları 30, 50 ve 100 derece ile sınırlandırılmış bir üçgen de bir hatadır. Bu tutarsız değildir, çünkü açıların toplamı 180 derecedir; ama gereksiz, çünkü bu açılardan sadece ikisinin belirtilmesi gerekiyor.
Çizim tutarsız veya (kısıtlamalar) fazlaysa, grafik penceresinin arka planı (normal siyah renk yerine) kırmızıya boyanır ve özellik penceresinde bir hata görüntülenir:

![Çözücü Hatası](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/13%20Cozucu%20Hatasi.png)

SolveSpace kolaylık sağlamak adına, çizimi tekrar tutarlı hale getirmek için kaldırılabilecek bir kısıtlama listesi hesaplar. Bunların hangi kısıtlamalar olduğunu görmek için fareyi özellik penceresindeki bağlantıların üzerine getirin; kısıtlama, grafik penceresinde vurgulanmış olarak görünecektir. Bu listedeki bir veya daha fazla kısıtlamayı silerek kullanıcı, çizimi tekrar tutarlı hale getirebilir.
Çözücü yakınsayamadığında farklı türde bir hata oluşur. Bu, çözücüde bir kusur olabilir veya imkansız geometri belirtildiği için oluşabilir (örneğin, kenar uzunlukları 3, 4 ve 10 olan bir üçgen; 3 + 4 = 7 < 10). Bu durumda, benzer bir hata mesajı görüntülenir, ancak bir şeyleri düzeltmek için kaldırılacak bir kısıtlama listesi yoktur. Sorun, kısıtlamaları kaldırarak veya düzenleyerek veya `Düzen → Geri Al`'ı seçerek çözülebilir.

## Referans Ölçüler 
( Menü Yolu: Sınırlandır → Ölçüyü Referans Yap / Yapma - Kısayol tuşu: E )
Varsayılan olarak, ölçülendirme geometriyi yönlendirir. Bir çizgi parçası 20,00mm uzunluğa sahip olacak şekilde sınırlandırılmışsa, bu uzunluk doğru olana kadar çizgi parçası değiştirilir.
Referans ölçülendirme bunun tersidir: Geometri ölçülendirmeyi yönlendirir. Bir çizgi parçasının uzunluğu üzerinde bir referans boyutu varsa, bu uzunluğu serbestçe değiştirmek yine de mümkündür ve boyut, bu uzunluk ne olursa olsun görüntülenir. Referans ölçümlendirme geometriyi kısıtlamaz.
Bir ölçülendirmeyi referans ölçümlendirmeye dönüştürmek için, Sınırlandır → Ölçüyü Referans Yap / Yapma’yı seçin. Görüntülenen uzunluk veya açıya eklenen "REF" ibaresi ile bir referans boyuta dönüşür. Bir referans ölçüye çift tıklamak hiçbir şey yapmaz (ölçüyü değiştirmek için metin kutusu görüntülenmez); ölçü kullanıcı tarafından değil geometri tarafından belirlenir, bu nedenle referans ölçü için yeni bir değer girmek anlamlı değildir.