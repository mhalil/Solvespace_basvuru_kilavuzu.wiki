Grupların listesini görüntülemek için Özellik penceresinin ana sayfasına gidin. Buna, Özellik penceresinin `sol üst köşesindeki bağlantı`dan veya `ESC` tuşuna basarak erişilebilir. Bir grubun sayfasını görüntülemek için listede adını tıklayın.
Tüm grupların bir adı vardır. Grup oluşturulduğunda varsayılan bir ad atanır (ör. "g008-extrude"). Kullanıcı bu ismi değiştirebilir; bunu yapmak için Özellik penceresinde grubun sayfasına gidin ve [`rename` (yeniden adlandır)] öğesini seçin.

![Grubu yeniden adlandır](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/17%20Grubu%20yeniden%20adlandir.png)

Bir katı oluşturan (örn. Ekstrüzyon ile veya döndürerek) gruplar, Özellik penceresindeki sayfada görüntülenen bir "`solid model as` (katı model olarak)" seçeneğine sahiptir. Grup, modele malzeme ekleyerek `birleşim` veya malzemeyi çıkararak `fark` olarak birleştirilebilir. Üçüncü bir seçenek, yalnızca her iki katının içine giren malzemeyi koruyan `kesişim`dir. Yani burada bulunan seçenekler ile iki katı maddenin `birleşimi`, `kesişimi` ya da `farkı` alınabilir.

`Birleşim`, `fark` ve `kesişim` işlemleri ya üçgen ağlar olarak ya da tam NURBS yüzeyleri olarak gerçekleştirilebilir. Üçgen ağların hesaplanması hızlı ve sağlamdır, ancak parçalı doğrusal segmentler olarak yaklaşılması için herhangi bir düzgün eğri gerektirirler. NURBS yüzey işlemleri o kadar sağlam değildir ve bazı geometri türleri için başarısız olacaktır; ancak bunlar tam olarak düzgün eğrileri temsil eder, bu da örneğin birçok parçalı doğrusal kenar yerine dairesel bir yayın tam bir daire olarak göründüğü bir DXF'yi dışa aktarmayı mümkün kılar.

![Katı Model Olarak (Birleştir, Çıkar ya da Kesişimi al)](https://github.com/mhalil/Solvespace_basvuru_kilavuzu/blob/main/grafikler/18%20Kat%C4%B1%20model.png)

Bu grupların da ürettikleri yüzeylerin (örneğin fark / çıkarma işlemi) rengini belirleyen bir rengi vardır. Rengi değiştirmek için, Özellik penceresinde grubun sayfasındaki renk örneklerinden birine tıklayın. (Şekil 18’e bakın, `solid model as` kısmındaki `color` seçeneği)
Grubun özellik penceresindeki sayfası, ayrıca tüm isteklerin ve tüm kısıtlamaların bir listesini içerir. Bir kısıtlamayı veya isteği tanımlamak için fareyi, (örneğin bir kısıtlama) adının üzerine getirin; (farenin üzerine geldiği kısıtlama) grafik penceresinde vurgulanmış olarak görünecektir. Seçmek için özellik penceresindeki bağlantıya tıklayın. Bu, grafik penceresinde gerçek nesnenin üzerine gelip tıklamaya eşdeğerdir.

## 3B’de Cizim Yap

