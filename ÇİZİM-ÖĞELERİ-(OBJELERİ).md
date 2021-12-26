![Çizim Öğeleri](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/007%20Cizim%20Ogeleri.png?raw=true)

## Yapı Geometrisi (Yardımcı Geometri)
Normal çalışmada, kullanıcı bir taslakta çizgi ve eğriler çizer. Bu eğriler üretilecek geometriyi tanımlar; sonuçta parmak freze, lazer veya başka bir kesici alet, bu eğriler boyunca kesecektir.
 
Bazı durumlarda son kısımda (geometrinin sonuçlanma kısmında) görünmemesi gereken bir çizgi (yardımcı çizgi) çizmekte fayda var. Örneğin, kullanıcı simetrik bir parça için bir merkez çizgisi çizmek isteyebilir; ancak bu merkez çizgisi yalnızca bir kılavuzdur ve aslında CAM verileriyle dışa aktarılmamalıdır. Bu çizgilere (sadece çizgi olmak zorunda değil) Yapı çizgileri (yardımcı çizgier) denir.

Bir öğeyi yalnızca yapı öğesi olarak işaretlemek için `Çizim → Yapıyı Değiştir`'i seçin (Kısayol tuşu `G`). Bir yapı öğesi, ekranda yeşil renkle çizilmesi ve varsayılan olarak dışa aktarma için geometriye (ekstrüde edilecek, tornalanacak veya süpürülecek bölüme) katkıda bulunmaması dışında diğer herhangi bir obje gibi davranacaktır. Ayrıca '`G`' klavye kısayolunu kullanarak yeni bir öğe çizerken yapı geometrisini değiştirebilirsiniz. 

## Referans noktası
Bu öeğe, tek bir nokta ile tanımlanır.

Referans noktası oluşturulduğunda bir çalışma düzlemi etkinse, o referans noktası her zaman çalışma düzleminde yer alacaktır. Hiçbir çalışma düzlemi aktif değilse, referans noktası 3d olarak serbest olacaktır. (Bu, örneğin bir çizgi parçasının uç noktaları dahil olmak üzere tüm noktalar için aynı davranıştır.)

Referans noktaları tipik olarak yapı geometrisi olarak kullanılır. Kullanıcı, çizgi bölümlerinin veya diğer öğelerin boyutlandırılmasını basitleştirmek için referans noktalarını yerleştirebilir.

## Çalışma Düzlemi
Bu varlık bir nokta ve bir normal ile belirtilir. Nokta orijinini, normal ise oryantasyonunu (yönülimi) tanımlar. 
Bir çalışma düzlemi, 2d'de (2 boyutta) bir taslak çizmeyi mümkün kılar. Bir çalışma düzlemi etkinse, çizilen tüm öğeler o çalışma düzleminde bulunmalıdır.

Açıkça çalışma düzlemleri oluşturmak neredeyse hiç gerekli değildir. Bunun yerine, Yeni Çalışma Düzlemi grubunda yeni bir taslak (çizim) oluşturun.

## Çizgi Parçası
Bu öğe, iki uç nokta (çizginin başlangıç ve bitiş noktaları) ile belirtilir. Bir çalışma düzlemi etkinse, iki uç nokta her zaman o çalışma düzleminde bulunur.

Çizgi Parçası (Bölümü / Segmenti) oluşturmak için `Çizim → Çizgi Parçası`'nı seçin ve ardından çizginin bir uç noktasına sol tıklayın. Ardından fare düğmesini bırakın; diğer uç nokta şimdi sürükleniyor.

Yeni oluşturulan çizgi parçasıyla bir bitiş noktası paylaşan başka bir çizgi parçası oluşturmak (çoklu çizgiden oluşan geometri üretmek) için tekrar sol tıklayın. Bu, kapalı çokgenler çizmenin hızlı bir yoludur.

Çizgi parçaları çizmeyi durdurmak / sonlandırmak için `Escape` tuşuna basın veya `farenin sağ tuşu`na tıklayın. Otomatik bir kısıtlama eklenirse, SolveSpace yeni çizgi parçaları çizmeyi de durduracaktır. (Örneğin, art arda sol tıklayarak ve ardından son kez sol tıklamadan önce imleci başlangıç noktasının üzerine getirerek kapalı bir çokgen çizin. Çoklu çizginin bitiş noktası, başlangıç noktasında uzanacak şekilde sınırlandırılacaktır ve bir kısıtlama eklendiğinden, SolveSpace çizimi durduracaktır.)

## Dikdörtgen
Bu öğe, kapalı bir eğri oluşturacak şekilde düzenlenmiş iki dikey ve iki yatay çizgi parçasından oluşur. Başlangıçta, dikdörtgen fare ile çapraz olarak zıt iki köşe ile belirtilir. Dikdörtgendeki doğru parçaları (ve noktalar), sıradan doğru parçalarıyla aynı şekilde sınırlandırılabilir.

Dört doğru parçası çizerek ve uygun kısıtlamaları ekleyerek aynı şekli elle çizmek te mümkün olacaktır. Dikdörtgen komutu, aynı şeyi çizmenin daha hızlı bir yoludur.

Çalışma düzlemi, "**yatay**" ve "**dikey**" ifadelerini tanımladığı için, dikdörtgen çizildiğinde çalışma düzlemi aktif olmalıdır. (Yani dikdörtgen komutu ile geometri çizilirken, mecburen yatay ve dikey sınırlama eklenmelidir, bir çalışma düzlemi aktif değilse yatay ve dikeyin neye göre, hangi yöne göre olduğu bilinemez, bu nedenle bir dikdörtgen çizildiğinde çalışma düzlemi aktif olmalıdır.)

Dikdörtgen oluşturmak için `Çizim → Dikdörtgen`'i seçin (Kısayol tuşu `R`)

## Çember / Daire
Bu öğe, merkez noktası, çapı ve normali ile belirtilir.

Çember oluşturmak için `Çizim → Çember`'i seçin (Kısayol tuşu `C`) ve ardından merkeze sol tıklayın. Ardından fare düğmesini bırakın; fare hareket ettirildiğinde çemberin çapı sürüklenir. Çapı yerleştirmek için tekrar sol tıklayın.

Bir çalışma düzlemi etkinse, o zaman merkez noktası o çalışma düzleminde olmalıdır ve dairenin normali çalışma düzleminin normaline paraleldir (bu, dairenin, çalışma düzleminin yüzeyinde olduğu anlamına gelir).

Hiçbir çalışma düzlemi aktif değilse, o zaman merkez noktası boşlukta serbest vaziyettedir ve dairenin yönünü belirlemek için normal (normali temsil eden oklar) sürüklenebilir (veya sınırlandırılabilir).

## Çember Yayı
Bu öğe, merkez noktası, iki uç noktası ve normali ile belirtilir.

Yayı oluşturmak için `Çizim → Çember Yayı`'nı seçin (Kısayol tuşu A) ve ardından uç noktalarından birine sol tıklayın. Ardından fare düğmesini bırakın; fare hareket ettirildiğine diğer uç nokta sürüklenir. Yay oluşturulurken merkez nokta da, tam bir yarım daire oluşturacak şekilde sürükleniyor.

Diğer uç noktayı yerleştirmek için tekrar sol tıklayın ve ardından merkezi istenen konuma sürükleyin. Yay, birinci noktadan ikinci noktaya saat yönünün tersine çizilir.

Çember Yayı, bir çalışma düzleminde çizilmelidir; boş alanda çizilemez.

## Noktada Teğet Yay / Radyus
Keskin bir köşeyi yuvarlamak için (örneğin, iki çizgi arasında), genellikle köşede her iki çizgiye de teğet olan bir yay (radyus) oluşturmak isteriz. 

Bu, çizgi ve yayın birleştiği yerde pürüzsüz bir görünüm oluşturacaktır. Bu yayları `Çizim → Çember Yayı`   ve `Sınırlandır → Paralel / Teğet` menü yollarındaki komutları kullanarak elle çizmek te mümkün olabilir, ancak bunları otomatik olarak oluşturmak daha kolaydır.

Komut uygulandığında çizgilerin ilk parçaları yapı çizgileri olacak ve yaya bağlanan iki yeni çizgi oluşturulacak. Yayın çapı (oluşan radyus çapı) daha sonra **Mesafe / Çap** veya **Eşit Uzunluk / Yarıçap** kısıtlamaları ile olağan şekilde sınırlandırılabilir.

Varsayılan olarak, teğet yayın (radyus) yarıçapı otomatik olarak seçilir. Bunu değiştirmek için, hiçbir şey seçilmeden `Çizim → Noktada Teğet Yay`'ı seçin. Özellik penceresinde yarıçapın belirtilebileceği bir ekran görünecektir. Bu ekranda, komut sonrası, orijinal çizgilerin ve eğrilerin korunup korunmayacağını, korunacaksa yapı çizgileriyle değiştirilip değiştirilmeyeceğini (üzerlerine kısıtlamalar koymak istiyorsanız bu yararlı olabilir) veya silinip silinmeyeceğini belirtmek de mümkündür.