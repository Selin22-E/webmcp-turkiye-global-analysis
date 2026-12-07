# MCP Bağlamı ve WebMCP Çalışma Mantığı

## 1. MCP (`evren-mcp`) ve WebMCP İlişkisi
Çalışmanın çıkış noktası, `emuzinun/evren-mcp` deposunda ele alınan MCP (Model Context Protocol) çalışma mantığıdır[cite: 99]. Bu çerçeveden yola çıkarak, web sayfalarının işlevlerini yapay zekâ ajanlarına standart ve yapılandırılmış araçlar olarak sunmayı hedefleyen **WebMCP** yaklaşımı incelenmiştir[cite: 99, 101].

## 2. WebMCP Nasıl Çalışır?
- **Tarayıcı Tabanlı ve Yapılandırılmış:** Aktif sekme içinde çalışır; ajanların arayüzü rastgele tahmin etmek yerine tanımlı parametre şemaları üzerinden işlevleri tetiklemesini amaçlar[cite: 101, 102].
- **Etkileşim Akışı:** Kullanıcı doğal dille talepte bulunur -> yapay zekâ ajanı sayfadaki aktif araçları keşfeder -> parametrelerle ilgili işlevi çağırır -> web sitesi yapılandırılmış yanıt döner[cite: 103].
- **Oturum Bağlamı:** İşlemler, kullanıcının açık tarayıcı oturumu içinde görünür biçimde gerçekleşir[cite: 103].

## 3. Stratejik Değer ve Uygulama Alanları
- **Stratejik Katkı:** Daha sistematik adım yürütme, daha düşük hata payı ve web sitelerinin yapay zekâ ajanlarına uyumlu hale gelmesi[cite: 102].
- **Potansiyel Alanlar:** E-ticaret işlemleri (sepet/stok/arama), karmaşık filtreleme, müşteri destek formları ve dijital asistan entegrasyonları[cite: 112].
