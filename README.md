 11.Hafta Veri Uygulaması ve Proje Önerisi

-Veri Uygulaması
Open-Meteo'nun ücretsiz API'sini kullanarak seçilen şehirlerin (Bursa, İstanbul, Ankara, İzmir) güncel sıcaklık ve rüzgar bilgisini gösteren basit bir web uygulaması yaptım.
Veri gelirken "Yükleniyor..." yazısı çıkıyor, bağlantı veya istek hatası olursa da ekranda hata mesajı görünüyor.

Dönem Projesi Önerisi: Görükle Kargo (Spica)

Kim için?
Görükle Kargo şubesinde çalışanlar ve kargosunun ne zaman teslim edileceğini merak eden müşteriler için.

Ne yapacak?
Kullanıcıların serbestçe yazdığı kısaltmalı ya da dağınık adresleri (`mh.`, `sk`, `no4` gibi) belirli kurallarla temizleyip düzeltecek. Sonra da çıkış ili, varış adresi, desi ve gönderim gününe bakıp kargonun tahmini kaç günde gideceğini söyleyecek. Uyguladığımız adres temizleme kurallarını da proje içinde açıkça yazacağız.

Ne yapmayacak?
Canlı harita/GPS üzerinden kurye takibi, ödeme alma ya da fatura kesme gibi işlemler olmayacak. Sadece adres düzeltme ve teslim süresi tahmini üzerine odaklanacağız.

Hangi veri kullanılacak?
`cikis_il, varis_adres, desi, gun, teslim_gun` sütunlarından oluşan örnek bir kargo veri seti hazırlayıp kullanacağız.
Örnek: `Bursa, "nilüfer görükle mh. 12.sk no4", 3, Pzt, 1`
