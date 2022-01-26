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

## Cark
Bu grup, düz bir çizimi (düzleme çizilmiş 2 boyutlu kapalı kontura sahip bir eskizi) alır ve bunu belirli bir eksen etrafında süpürerek bir katıya dönüştürür. Çark grubu oluşturulduğunda aktif olan gruptan kesit alınır , yani aktif grupta çizilen eskiz çarkın kesit yapısıdır. 

Çark grubu oluşturmak için bir çizgiyi seçip `Yeni Grup → Çark`'ı seçin (kısayol tuşu: `Shift+L`). Seçilen doğru parçası, dönüş eksenini belirtir. Çark grubu oluşturmanın bir başka yöntemi ise bir nokta ve bir çizgi parçası ya da normal doğrultusu seçmek, sonrasında `Shift+L` kısayolunu kullanmaktır.

Kesit, eğri boyunca süpürüldüğü için kendi kendisiyle kesişmemelidir. Kesit dönme eksenini keserse, kendisini keseceği için  işlem başarısız olur.

![Çark komutu uygulanacak eskiz (kesit)](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/29%20Cark%20Kesiti.png)

![Çark komutu sonrası oluşan Katı Model](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/30%20Cark.png)

## Dondur/Cevir
Bu grup düz bir çizim alır ve bunu belirli bir eksen etrafında süpürerek bir katı dönüş oluşturur. Bu grup ile Çark grubu arasındaki fark, Döndür komutunun eskizi (çizimi) tam 360 derece süpürmemesidir. Ortaya çıkan katı model, belirli bir açıyla sürüklenebilir veya sınırlandırılabilir. 360 derecenin ötesine sürüklenirse, bu, Çark grubuyla tamamen aynı katıyı oluşturacaktır.

Çark komutu anlatılırken çizilen eskize, döndür komutu uygulanıp kesit belirli bir açıya kadar sürüklenirse oluşan örnek görüntüyü aşağıda görebilirsiniz.

![Döndür komutu sonrası oluşan katı model](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/31%20Dondur.png)

## Helis
Bu grup, düz bir çizimi (düzlem yüzeyde yapılan iki boyutlu kapalı kontura sahip bir eskizi) alır ve belirli bir eksen etrafında süpürürken aynı zamanda o eksen boyunca öteler. Sonuç olarak, vida dişleri veya diğer bükülmüş yüzeyleri modellemek için kullanılabilen sarmal bir yüzey oluşur. En yaygın iki yaklaşım, spiral bir şekil oluşturmak için çizim düzleminde bir eksen veya standart ekstrüzyonun bükülmüş bir versiyonu gibi davranan bir şey oluşturmak için çizim düzlemine dik bir eksen kullanmaktır.

![Helis Yay](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/32%20Helis%20Yay.png)

Bir Helis grubu oluşturulduğunda, sarmalın ekseni boyunca bir yapı hattı da oluşturulacaktır. Bu çizginin uçlarını veya eksen üzerindeki diğer noktaları sürüklemek, sarmal ekstrüzyonun uzunluğunu değiştirecektir. Eksen üzerinde olmayan noktaları sürüklemek, bir `Döndür` grubuna benzer şekilde sarmalın açısını değiştirir. Bir sarmalın açısı, çok uzun spiral şekillerin veya bir cıvata üzerindeki tüm dişlerin tek bir grupta oluşturulmasına izin vermek için 360 dereceden çok daha fazla olabilir.

![Helis Cıvata](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/33%20Helis%20Civata.png)

## Bagla / Montajla
SolveSpace'de "parça" dosyaları ve "montaj" dosyaları arasında bir ayrım yoktur; bir dosyayı diğerine bağlamak her zaman mümkündür. Bir "montaj", yalnızca bir veya daha fazla parçayı birbirine bağlayan bir parça dosyasıdır.

Bağlantılı dosyası, montaj (derleme) içinde düzenlenemez. Tam olarak kaynak dosyada göründüğü gibi karşımıza çıkar, ancak isteğe bağlı bir konum ve yönlendirme ile dahil edilmiştir. Bu, bağlantılı parçanın altı serbestlik derecesine sahip olduğu anlamına gelir.

Parçayı taşımak (çevirmek) için üzerinde herhangi bir noktayı tıklayın ve sürükleyin. Parçayı döndürmek için herhangi bir noktayı tıklayın ve `Shift+Farenin Sol tuşu` ile Sürükleyin veya `Ctrl+Farenin Sol tuşu` ile Sürükleyin. Parçanın konumu ve yönü, diğer herhangi bir geometrinin kısıtlandığı şekilde, kısıtlamalarla sabitlenebilir.

Parça ayrıca altı serbestlik dereceli bir 3Dconnexion kontrolör ile dönüştürülebilir. Bir montajdaki bir parçayı manipüle etmek için, o parça içindeki herhangi bir objeyi seçin (örneğin, bir nokta, bir çizgi parçası veya bir normal). 3Dbağlantı denetleyicisi, görünümü dönüştürmek yerine o kısmı hareket ettirir.

Ekranın içine veya dışına istenmeyen bir dönüş yapmamaya dikkat edin, çünkü bu hareket kolayca algılanamayabilir.

Parçayı ekrana dik olana en yakın koordinat ekseni (x, y veya z ekseni) etrafında tam olarak doksan derece döndürmek için `Düzenle → İçe Aktarılanları 90° Döndür`'ü seçin. Bağlı gruptaki bir obje seçilirse, o gruptaki parça döndürülür. Bir içe aktarma grubu etkinse, etkin gruptan parça döndürülür.

**Aynı Yön** kısıtlaması, özellikle montaj parçaları bağlanırken kullanışlıdır. Bu tek kısıtlama, bağlantılı parçanın dönüşünü tamamen belirler. (Bağlantılı kısımda bir normal seçin, onu sınırlamak için başka bir normal seçin ve `Sınırlandır → Aynı` Yön'i seçin).

Bağlantılı kısım ayrıca ilişkili bir ölçek faktörüne sahiptir. Bu, parçanın daha küçük veya daha büyük bir versiyonunu bağlamayı mümkün kılar. Ölçek faktörü negatifse, parça ölçek faktörünün mutlak değeri ile ölçeklenir ve aynalanır.

![Montaj - Ölçek Değeri](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/34%20Montaj%20Olcek.png)

SolveSpace ayrıca elektronik tasarım araçlarından baskılı devre kartlarını tanımlayan IDF (.emn) dosyalarını içe aktarma yeteneğine de sahiptir. Bu, muhafazaları tasarlamak ve bir montaj içindeki uyumu kontrol etmek için kullanışlıdır. Çizim objeleri ve devre kartını bir ekstrüzyon oluşturulacak ve ölçüm almak için kullanılabilir.

Dışa aktarım gruplarının özel bir "**solid model as** (_katı model olarak_)" seçeneği vardır: olağan "**birleşim**", "**fark**" ve "**kesişim**"e ek olarak, "birleştirme" seçeneğine sahiptirler. "**Montaj**" seçeneği, birbiriyle karışmaması (engellememesi) gereken parçalar bir montajda birleştirilirken kullanılmalıdır. Montajın karışmadığını doğrulamak için, `Analiz Et → Engelleyen Parçaları Göster`'i seçin.

Montaj komutu ile oluşturulan içe aktarma grubu, kapalı bir kontur oluşturan bir çizim içeriyorsa, bu grup, kontur aynı dosya içinde çizilmiş gibi aynı şekilde ekstrüde edilebilir. Bu, A dosyasına bir bölüm çizmenin, bu bölümü B dosyasına içe aktarmanın (bazı keyfi öteleme ve döndürmelerle) ve ardından B dosyasındaki parçanın bir özelliğini oluşturmak için ekstrüde etmenin mümkün olduğu anlamına gelir. A dosyasında yapılacak herhangi bir değişiklik, parça yeniden oluşturulduğunda B dosyasına iletilecektir.

Benzer şekilde, A dosyasına açık bir bölüm çizmek, bu bölümü B dosyasına bağlamak ve daha sonra bu bölümü kapatmak için B dosyasına ek çizgiler veya eğriler (aynı grupta veya başka bir grupta) çizmek mümkündür. C dosyası B dosyasına bağlanırsa, kapalı bölüm ekstrüde edilebilir. Bu, kullanıcının orijinaldeki bir değişikliğin o geometriyi kullanan tüm parçalara yayılacağı şekilde birden çok dosyadaki bölümleri veya bir bölümün bölümlerini yeniden kullanmasına olanak tanır.

Bir montaj dosyası yüklendiğinde, SolveSpace bağlantılı dosyaların tümünü de yükler. Bağlantılı dosyalar mevcut değilse, bir hata oluşur. Bir montaj dosyasını başka bir bilgisayara aktarırken, bağlantılı tüm dosyaları da aktarmak gerekir.

## Cizgi Bicimleri/Stilleri
Bir çizginin veya eğrinin rengini, çizgi genişliğini veya diğer yardımcı çizgi (kozmetik) özelliklerini doğrudan değiştirmek asla mümkün değildir. Bunun yerine, bir öğenin kozmetik özellikleri, o öğe bir çizgi biçimine (stilini) atanarak belirtilebilir. Biçim rengi, çizgi genişliğini, metin yüksekliğini, metin kaynağını, metin dönme açısını ve bir nesnenin ekranda ve dışa aktarılan bir dosyada nasıl görüneceğini (ve olup olmayacağını) belirleyen diğer bazı özellikleri belirtir.

SolveSpace'in temel renk şeması, varsayılan biçimler (stiller) tarafından tanımlanır. Bunları görüntülemek için, Özellik penceresindeki ana ekrandan "`line styles` (_çizgi biçimleri/stilleri_)"ni seçin. Örneğin, çizgilerin varsayılan olarak beyaz, kısıtlamaların mor ve noktaların yeşil olarak belirlendiği yer burasıdır. Varsayılan biçimler değiştirilebilir. Bu değişiklikler kullanıcı yapılandırmasına (Windows'ta kayıt defteri, diğer platformlarda bir .json dosyası) kaydedilecek ve o bilgisayarda açılan tüm dosyalara uygulanacaktır.

![Çizgi Biçimleri](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/35%20Cizgi%20Bicimi.png)

Çizimi güzelleştirmek (Kozmetik) veya başka amaçlar için özel biçimler oluşturmak da mümkündür. (Örneğin, lazer kesiciler, kesilecek gücü ve beslemeyi belirtmek için genellikle bir çizginin rengini kullanır.) Özel bir biçim oluşturmak için stil ekranında "`create a new custom style` (_yeni bir özel stil oluştur_)"ui seçin. Yeni stil, `s-100-new-custom-style` (_s-100-yeni -özel-biçim_) varsayılan adı ile stiller listesinin altında görünecektir.

![Yeni Özel Çizgi Biçimi/Stili](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/36%20Yeni%20Cizgi%20Bicimi.png)

Bir stili değiştirmek için stiller listesindeki bağlantısını tıklayın. Renk, her bileşenin 0 ile 1 arasında olduğu kırmızı, yeşil, mavi seçenekleri olarak belirtilir. Çizgi genişliği piksel, inç veya milimetre olarak belirtilebilir. Çizgi genişliği piksel cinsinden belirtilirse, dışa aktarılan bir dosyadaki çizgi genişliği ekrandaki yakınlaştırma düzeyine bağlı olacaktır. Kullanıcı görüntüyü uzaklaştırırsa (böylece model ekranda daha küçük görünür), geometri küçülür, ancak piksel cinsinden ölçülen çizgiler aynı boyutta kalır; bu, dışa aktarılan dosyadaki modele kıyasla çizgilerin daha kalın görüneceği anlamına gelir.

Öğeler (çizgiler, çemberler veya yaylar gibi) bir çizgi stiline atanabilir. Bunu yapmanın bir yolu, Özellik penceresinde istenen çizgi stilinin ekranına girmek ve ardından istenen objeleri seçmektir. Ardından metin penceresindeki "`assign to style  ...` (_... stilini ata_)" bağlantısını tıklayın. Bunu yapmanın başka bir yolu, varlığa sağ tıklayıp bağlam menüsünü kullanarak stile atamaktır.

![Yeni Çizgi Biçimini Uygula](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/37%20Cizgi%20Bicimi%20Ata.png)

![Çizgi Biçiminin Uygulanmış Hali](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/38%20Cizgi%20Bicimi%20Atanmis.png)

Yorumlara da (`Sınırlandır → Yorum`) biçim (stil) atanabilir. Stil, metin yüksekliğini, metnin derece cinsinden dönüş açısını ve metnin hangi noktadan (üst, alt, sol, sağ, orta) hizalanacağını belirtmek için kullanılabilir. Izgarası Yakalama (`Görünüm → Izgarayı Göster`, `Düzenle → Seçimi Izgaraya Tuttur`) genellikle kozmetik metin oluştururken kullanışlıdır.

Kullanıcı tarafından oluşturulan stiller, geometriyle birlikte .slvs dosyasına kaydedilir. Kullanıcı tarafından oluşturulan stiller içeren bir parça bağlanırsa, stiller içe aktarılmaz; ancak bağlantılı varlıklar için stil tanımlayıcıları korunur. Bu, kullanıcının bağlanan (yani, "montajlanan") dosyadaki çizgi stillerini belirleyebileceği anlamına gelir.

Bir biçim/stil gizlenmişse, o stildeki tüm nesneler, grupları gösterilse bile gizlenecektir. Bir stil dışa aktarılabilir olarak işaretlenmemişse, o stildeki nesneler ekranda görünür, ancak dışa aktarılan bir dosyada görünmez. Bu davranış, yapı hatlarının davranışına benzer.

![Çizgi biçimini ekrandan göster/gizle](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/39%20Cizgi%20Bicimini%20Gizle.png)