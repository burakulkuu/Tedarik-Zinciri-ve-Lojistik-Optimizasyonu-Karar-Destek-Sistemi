# Tedarik Zinciri ve Lojistik Optimizasyonu Karar Destek Sistemi (KDS)

**Toplam Sahip Olma Maliyeti (TCO)** bazlı tedarikçi seçimi yapan, bölgesel depo dağıtım maliyetlerini minimize eden, **+%30 talep artışı stres testi** uygulayan ve sonuçları yönetici özet ekranında görselleştiren uçtan uca Excel tabanlı **Karar Destek Sistemi (KDS)**.

---

## 🎯 Projenin Amacı
- **Tedarikçi Seçimi (TCO ve Performans):** Kritik parçalar (`PRC-101`, `PRC-202`) için yalnızca birim fiyatına değil; kalite, performans ve toplam sahip olma maliyetine göre en uygun ve alternatif tedarikçileri belirlemek.
- **Bölgesel Lojistik Optimizasyonu:** 5 farklı bölgenin talebini en düşük birim nakliye maliyetini sağlayacak şekilde **Gebze Ana Depo** ve **İzmir Bölge Deposu** arasında optimize etmek.
- **Risk ve Duyarlılık Analizi (+%30 Stres Testi):** Bölgesel talepte yaşanabilecek ani +%30'luk artış senaryosunda bütçe etkisini ve tedarik zinciri dayanıklılığını ölçmek.
- **Yönetici Raporlaması:** Tüm operasyonel çıktıları sade ve anlaşılır bir **Yönetici Dashboard** ekranında birleştirmek.

---

## 📂 Çalışma Kitabı Yapısı
1. **`TCO ve Performans`:** Tedarikçi tekliflerini ve performans metriklerini analiz ederek her parça için `En Uygun` ve `Alternatif` tedarikçileri belirler.
2. **`Sevkiyat ve Talep`:** Bölgesel talep verilerini, risk oranlarını ve depo-bölge arası birim sevkiyat maliyet matrisini barındırır.
3. **`Lojistik_Optimizasyon`:** Dinamik arama ve karar formülleriyle en uygun depoyu seçen, aylık normal bütçeyi ve +%30 stres testi maliyetlerini hesaplayan ana optimizasyon motorudur.
4. **`Yonetici_Dashboard`:** Karar vericiler için hazırlanan özet ekran:
   - **KPI Kartları:** Toplam Aylık Lojistik Bütçesi, Stres Testi Maliyeti ve Depo Bazlı Bölge Sayıları.
   - **Tedarikçi Özeti:** Parça kodlarına göre seçilen en uygun tedarikçiler.
   - **Bölgesel Maliyet Tablosu ve Grafiği:** Bölgelere göre maliyet dağılımı tablosu ve sütun grafiği.

---

## 🛠️ Kullanılan Yöntemler ve Excel Fonksiyonları
- **Formüller:** `İNDİS/KAÇINCI` (`INDEX/MATCH`), iç içe `EĞER` (`IF`), `MİN`, `EĞERSAY` (`COUNTIF`), `TOPLA` (`SUM`)
- **Endüstri Mühendisliği Yaklaşımları:** Toplam Sahip Olma Maliyeti (TCO), Depo-Bölge Tahsis Optimizasyonu, Duyarlılık ve Stres Testi Analizi
- **Görselleştirme:** Yönetici KPI Kartları, Finansal Özet Tabloları ve Sütun Grafikleri
