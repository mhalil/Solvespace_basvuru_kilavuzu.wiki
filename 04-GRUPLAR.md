Grupların listesini görüntülemek için Özellik penceresinin ana sayfasına gidin. Buna, Özellik penceresinin `sol üst köşesindeki bağlantı`dan veya `ESC` tuşuna basarak erişilebilir. Bir grubun sayfasını görüntülemek için listede adını tıklayın.
Tüm grupların bir adı vardır. Grup oluşturulduğunda varsayılan bir ad atanır (ör. "g008-extrude"). Kullanıcı bu ismi değiştirebilir; bunu yapmak için Özellik penceresinde grubun sayfasına gidin ve [`rename` (yeniden adlandır)] öğesini seçin.

![Grubu yeniden adlandır](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/17%20Grubu%20yeniden%20adlandir.png)

Bir katı oluşturan (örn. Ekstrüzyon ile veya döndürerek) gruplar, Özellik penceresindeki sayfada görüntülenen bir "`solid model as` (_katı model olarak_)" seçeneğine sahiptir. Grup, modele malzeme ekleyerek `birleşim` veya malzemeyi çıkararak `fark` olarak birleştirilebilir. Üçüncü bir seçenek, yalnızca her iki katının içine giren malzemeyi koruyan `kesişim`dir. Yani burada bulunan seçenekler ile iki katı maddenin `birleşimi`, `kesişimi` ya da `farkı` alınabilir.

`Birleşim`, `fark` ve `kesişim` işlemleri ya üçgen ağlar olarak ya da tam NURBS yüzeyleri olarak gerçekleştirilebilir. Üçgen ağların hesaplanması hızlı ve sağlamdır, ancak parçalı doğrusal segmentler olarak yaklaşılması için herhangi bir düzgün eğri gerektirirler. NURBS yüzey işlemleri o kadar sağlam değildir ve bazı geometri türleri için başarısız olacaktır; ancak bunlar tam olarak düzgün eğrileri temsil eder, bu da örneğin birçok parçalı doğrusal kenar yerine dairesel bir yayın tam bir daire olarak göründüğü bir DXF'yi dışa aktarmayı mümkün kılar.

![Katı Model Olarak (Birleştir, Çıkar ya da Kesişimi al)](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/18%20Kat%C4%B1%20model.png)

Bu grupların da ürettikleri yüzeylerin (örneğin fark / çıkarma işlemi) rengini belirleyen bir rengi vardır. Rengi değiştirmek için, Özellik penceresinde grubun sayfasındaki renk örneklerinden birine tıklayın. (Şekil 18’e bakın, `solid model as` kısmındaki `color` seçeneği)
Grubun özellik penceresindeki sayfası, ayrıca tüm isteklerin ve tüm kısıtlamaların bir listesini içerir. Bir kısıtlamayı veya isteği tanımlamak için fareyi, (örneğin bir kısıtlama) adının üzerine getirin; (farenin üzerine geldiği kısıtlama) grafik penceresinde vurgulanmış olarak görünecektir. Seçmek için özellik penceresindeki bağlantıya tıklayın. Bu, grafik penceresinde gerçek nesnenin üzerine gelip tıklamaya eşdeğerdir.

## 3B’de Cizim Yap
Bu, kullanıcının çizgiler, daireler, yaylar ve diğer eğriler çizebileceği yeni bir boş grup oluşturur.
Nihai amaç, genellikle kapalı bölümler (üçgen veya dairesel kesikli bir kare veya daha karmaşık bir şekle sahip bir kare gibi) çizmektir. Bu bölümler, sonraki gruplar için bir girdidir. Örneğin, bir ekstrüzyon grubu, düz bir bölüm (kapalı bir dair, eğri ya da çokgen çizimi) alır ve bunu bir katı oluşturmak için kullanır.

Gruptaki tüm öğeler kapalı döngüler halinde birleştirilebiliyorsa, bu durumda döngülerin kapsadığı alan çok koyu mavi renkte gölgelenir. Bu, sonraki bir grup tarafından süpürülecek veya ekstrüde edilecek veya döndürülerek katılanacak alandır.

## Yeni Calisma Duzleminde Cizim Yap
Bu, yeni bir "`3B'de Çizim Yap`"a benzer yeni bir boş grup oluşturur. Aradaki fark, "`Yeni Çalışma Düzleminde Çizim Yap`"ın aynı zamanda bir çalışma düzlemi oluşturmasıdır. Çalışma düzlemi, çizim oluşturulduğunda seçilen objelere göre oluşturulur. Bunlar şunlar olabilir:

**Bir nokta ve iki doğru parçası**
Yeni çalışma düzleminin başlangıç noktası belirtilen noktadadır. Bir nokta ve iki çizgi parçası seçiliyken ve `Yeni Grup → Yeni Çalışma Düzleminde Çizim Yap` menü yolu ile komut çalıştırılırsa, Seçilen nokta orijin yani merkez olmak üzere, seçili iki çizgi ile çakışık bir çalışma düzlemi oluşturulacak, Çalışma düzlemi iki çizgiye paraleldir.  (yani, kullanıcı o yüzey/düzlem üzerinde çizim yapacaktır).

**Bir Nokta**
Yeni çalışma düzleminin başlangıç noktası, belirtilen noktadadır. Çalışma düzlemi, taban koordinat sistemine diktir; örneğin, yatay ve dikey eksenleri +y ve -z yönlerinde veya +x ve +z yönlerinde veya herhangi bir başka kombinasyonda olabilir.
Çalışma düzleminin oryantasyonu, çalışma düzlemi oluşturulduğunda görünümün konumundan çıkarılır; görünüm en yakın ortografik görünüme yakalanır ve çalışma düzlemi buna hizalanır.
Bir parça çoğunlukla doksan derecelik açılardan oluşuyorsa, bu, çalışma düzlemleri oluşturmanın hızlı bir yoludur.

Yeni grubun ilişkili çalışma düzlemi, otomatik olarak etkin çalışma düzlemi olarak ayarlanır.

Bu gruptaki öğeler kapalı eğriler oluşturmuyorsa ekranda bir hata mesajı görüntülenir ve boşluk boyunca kırmızı bir çizgi çizilir. Eğrilerin tümü eş düzlemli değilse de bir hata görüntülenir. Konfigürasyon kısmından `check sketch for closed contour` (_kapalı kontur için eskizi kontrol et_) ayarını kapatırsanız, oluşturulan eskizin/çizimin, kapalı geometri oluşturup oluşturmadığı kontrol edilmez ve ekranda hata mesajı ve kırmızı çizgi gösterilmez.

![Kapalı olmayan kontur](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/19%20Kapali%20olmayan%20kontur.png)

## Adim Otele (Dogrusal Cogalt)
Bu grup, aktif gruptaki geometriyi alır ve düz bir çizgi boyunca birçok kez kopyalar.
Adım öteleme grubu oluşturulduğunda, bir çalışma düzlemi etkinse, öteleme vektörü bu çalışma düzlemine paralel olmalıdır. Aksi takdirde, öteleme vektörü boş uzayda herhangi bir yere gidebilir.

Oluşturulacak kopya sayısı kullanıcı tarafından belirlenir. Bu değeri değiştirmek için grup sayfasındaki metin penceresindeki [`change` (_değiştir_)] bağlantısını tıklayın. (Şekil 20)

Kopyalar tek taraflı veya iki taraflı ötelenebilir. Kopyalar bir tarafa ötelenmişse, orijinal eskiz (taslak), tüm kopyaların solunda (veya üstünde, altında vb.) görünecektir. Kopyalar iki tarafa ötelenmişse, orijinal kopyaların ortasında görünecektir. (Şekil 20 ve 21)

![Tek Taraflı Adım Ötele](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/20%20Adim%20Otele.png)

![Çift Taraflı Adım Ötele](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/21%202%20tarafli%20Adim%20Otele.png)

Adımlayarak Ötele komutu ile oluşturulacak kopyalar, orijinalinden veya 1 numaralı kopyadan (copy #1) başlayarak ötelenebilir. Öteleme işlemi, orijinalden başlıyorsa, öteleme orijinali içerecektir. (Yani ötelemenin 1. elemanı her zaman çizilen geometri olacak ve orijinal konumunda üretilecektir.) Öteleme komutu 1 numaralı kopyadan (copy #1) başlıyorsa, orijinal çıktıya dahil edilmez. (Böylece 1 elemanlı bir adım, giriş geometrisinin tek bir kopyasını oluşturur ve kullanıcının bunu uzayda herhangi bir yere çevirmesine olanak tanır.)

Etkin grup bir eskiz (taslak) çizimiyse (3d çizim, yeni çalışma düzleminde çizim), çizim kademeli olarak tekrarlanır. Bu durumda, kullanıcı tipik olarak bir bölüm çizer, adım atar ve o bölümü tekrar eder ve ardından adımı çıkarır ve tekrar eder.

Aktif grup bir katı ise (ekstrüde edilmiş, helislenmiş, döndürmüş), katı model adımlanır ve tekrarlanır (adım adım kopyası çıkarılır). Bu durumda, kullanıcı bir bölüm çizecek, bölümü ekstrüde edecek ve ardından ekstrüzyonu adım adım tekrarlayacaktır.

Bazı durumlarda, bu iki olasılık (adım ekstrüzyonla & ekstrüzyonu adımla) eşdeğerdir. Çevirme vektörü kesit düzlemine paralel değilse, o zaman sadece ikinci seçenek çalışacaktır.

![Katıyı doğrusal olarak çoğalt/kopyala](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/22%20Katiyi%20Otele.png)

## Adim Dondur (Dairesel Cogalt)
Bu grup, aktif gruptaki geometriyi alır ve bir daire boyunca defalarca kopyalar.
Grubu oluşturmadan önce, kullanıcı dönme eksenini seçmelidir. Bunu yapmanın bir yolu, bir nokta ve bir doğru parçası veya bir normal seçmektir; dönme ekseni noktadan geçer ve doğru parçasına paralel veya normaldir.

Bir çalışma düzlemi aktifse, sadece bir noktayı seçmek de mümkündür; bu durumda, dönme ekseni o noktadan geçer ve çalışma düzlemine diktir. Bu, dönüşün çalışma düzlemi düzlemi içinde kaldığı anlamına gelir.

![Aktif Çalışma Düzleminde Dairesel Olarak Çoğalt / Kopyala](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/23%20Aktif%20Calisma%20Duzleminde%20Adimla%20Dondur.png)

Bir çalışma düzlemi aktifse, sadece bir noktayı seçmek de mümkündür; bu durumda, dönme ekseni o noktadan geçer ve çalışma düzlemine diktir. Bu, dönüşün çalışma düzlemi düzlemi içinde kaldığı anlamına gelir.

Adım ve tekrar seçenekleri (tek taraflı / iki taraf, orijinal ile / kopya #1 ile), adım öteleme gruplarıyla aynıdır.

Kopya sayısı, `adım öteleme` ile aynı şekilde belirtilir. Döndürülmüş geometri henüz sınırlandırılmamışsa, kopyalar bir daire etrafında eşit aralıklarla yerleştirilecektir; örneğin 5 kopya istenirse boşluk 360 / 5 = 72 derece olur.

Kopyaları tam bir daireden daha az (veya daha fazla) boyunca yerleştirmek için, fare ile kopyalardan birinin üzerindeki bir noktayı sürükleyin; adım dönüş açısı değiştirildiği için geri kalan her şey takip edecektir. Kısıtlamalar (örneğin bir açı kısıtlaması veya bir konum üzerinde nokta kısıtlaması) dönüş açısını tam olarak belirtmek için kullanılabilir.

![Dairesel olarak çoğalt ve kısıtla](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/24%20Adimla%20Dondur%20Kisitla.png)

![Dairesel olarak çoğalt ve Çıkart](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/25%20Adimla%20Dondur%20Cikart.png)

## Katila, Uzat (Ekstrude et)
Bu grup düz bir bölüm alır ve onu bir katı oluşturmak için ekstrüde eder, (düzlemi, normali yönünde uzatarak katılar). Düz kısım, extrude grubu oluşturulduğunda grubun aktif olan kısmından alınır. (Bu genellikle çalışma düzleminde bir çizimdir veya 3B'de bir çizimdir, ancak bir adım ve tekrar da olabilir.)

Eskiz (Çizim) tek taraflı veya çift taraflı (simetrik) ekstrüde edilebilir. Çizim tek taraflı ekstrüde edilirse, oluşan yeni katı parça, orijinal çizimin tamamen üst veya  alt kısmında oluşur. Ekstrüzyon yönünü ve ayrıca ekstrüzyon derinliğini belirlemek için yeni yüzeyde bir noktayı sürükleyin. Ekstrüzyon derinliği yaklaşık olarak doğru göründüğünde, kısıtlamalar kullanılarak tam olarak belirlenebilir. Örneğin, kullanıcı yeni ekstrüde edilmiş kenarlardan birinin uzunluğunu sınırlayabilir.

Çizim çift taraflı (simetrik) ekstrüde edilirse, orijinal çizim, yeni katının tam orta noktasında yer alır. Bu, katının orijinal çizim düzlemine göre simetrik olduğu anlamına gelir. Parça simetriye sahip olduğunda sonraki boyutlandırma genellikle daha basit hale gelir, bu nedenle mümkün olduğunda çift taraflı ekstrüzyon yapmak yararlıdır.

Katılama (Ekstrüde) Grubu oluşturulduğunda, bir çalışma düzlemi etkin olmalıdır ve ekstrüzyon yolu otomatik olarak o çalışma düzlemine normal (yönde) olacak şekilde sınırlandırılır. Bu örneğin, bir dikdörtgenin, bir dikdörtgen prizma oluşturacak şekilde ekstrüde edildiği anlamına gelir. Ekstrüzyon bir serbestlik derecesine sahiptir, bu nedenle tek bir mesafe kısıtlaması onu tamamen sınırlayacaktır. (Eğer `Yeni Grup → 3d’de Çizim Yap` (kısayol tuşu: `Shift+3`) seçeneği kullanılarak 3B uzayında, yani ekrana bakış açımız  düzleminde bir eskiz çizer, çizim yaparsak) Ekstrüzyon oluşturmadan önce diğer çalışma düzlemi seçilerek (`Çizim → Çalışma Düzleminde`), çizimin, çizildiği çalışma düzleminden farklı bir çalışma düzlemine dik ekstrüzyon oluşturmak mümkündür. Bu, eğri ekstrüzyonlar oluşturmak için kullanılabilir.

Varsayılan olarak, yeni bir ekstrüzyon grubunda hiçbir çalışma düzlemi etkin değildir. Bu, kısıtlamaların 3 boyutlu olarak uygulanacağı anlamına gelir; örneğin, bir uzunluk kısıtlaması, bir düzleme yansıtılan uzunluk üzerinde değil, gerçek uzunluk üzerinde bir kısıtlamadır. Bu genellikle istenen davranıştır, ancak bir çalışma düzlemini olağan şekilde etkinleştirmek mümkündür (onu seçip ardından `Çizim → Çalışma Düzleminde`'yi seçerek).

![3d'de Eskiz Çiz](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/26%203d'de%20eskiz.png)

![Eskizi, XZ Düzleminde Katıla](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/27%20XZ%20Duzleminde%20Katila.png)

![Eskizi, YZ Düzleminde Katıla](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/28%20YZ%20Duzleminde%20Katila.png)