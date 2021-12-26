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