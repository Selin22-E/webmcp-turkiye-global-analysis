# WebMCP Teknolojisi ve Türkiye / Global Şirketlerde Kullanım Analizi

Bu depo; **MCP (`evren-mcp`)** çalışma mantığından hareketle **WebMCP** kavramını inceleyen, yerel pazarda (**THY, Pegasus, Hepsiburada, N11, Yemeksepeti, Getir**) yapılan kontrolleri ve **10 global şirketin** Chrome DevTools (`Application > WebMCP > Available Tools`) üzerinden birebir incelenmesini içeren araştırma çalışmasını barındırır[cite: 99, 104, 105, 106, 107, 108, 109, 110, 111].

> **Yöntem ve Şeffaflık Notu:** Global şirket bulguları, yapay zekâ metin üretimiyle değil, Chrome DevTools üzerinden kontrol edilen sayfalardaki anlık gözlemlere dayanmaktadır[cite: 104, 109, 111]. Araç bulunamaması veya sayfa bazlı farklılıklar, inceleme anındaki sayfa/ortam durumunu yansıtır ve kesin/kalıcı bir yargı yerine mevcut gözlem kapsamını gösterir[cite: 109, 110, 111].

---

## Öne Çıkan Bulgular

- **Yerel Pazar Kontrolü:** Hepsiburada, N11, Yemeksepeti, Getir, Pegasus ve THY siteleri incelenmiş; yapay zekâ/MCP entegrasyonu tarafında öne çıkan örneğin **Türk Hava Yolları (THY)** olduğu gözlemlenmiştir[cite: 99].
- **Global İnceleme (10 Şirket):** Chrome DevTools üzerinde ana sayfa, arama ve ürün sayfaları incelenmiş; **5 şirkette** araç tespit edilirken **5 şirkette** kontrol edilen sayfalarda araç görülmemiştir[cite: 104, 105, 106, 107, 108, 109, 111].
- **Tespit Edilen Araç Sayıları:** ASUS (`7` araç), NETGEAR (`5` araç - Arama sayfası / `3` araç - Ana sayfa), OpenAI (`5` araç), IKEA (`2` araç) ve Target (`2` araç); Amazon, eBay, Walmart, Shopify ve Microsoft'ta incelenen sayfalarda `0` araç gözlemlenmiştir[cite: 105, 106, 107, 108, 109, 110].

---

## Depo İçeriği

- `README.md` — Proje özeti, temel bulgular, yöntem notu ve depo haritası.
- `docs/webmcp-ve-mcp-cercevesi.md` — MCP (`evren-mcp`) bağlamı, WebMCP çalışma mantığı, stratejik değer ve uygulama alanları[cite: 99, 101, 102, 103, 112].
- `docs/turkiye-ve-global-analiz.md` — Türkiye pazarındaki kontrol notları, 10 global şirketin DevTools bulguları ve kapsam sınırları[cite: 99, 104, 105, 106, 107, 108, 109, 110, 111].
- `references/kaynaklar.md` — Referans alınan GitHub deposu, yerel kontrol listesi ve resmi WebMCP/DevTools/W3C kaynakları[cite: 99, 113].
