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