# Türkiye ve Global Şirketlerde WebMCP Gözlemleri

## 1. Türkiye Pazarında Yapılan Kontrol
Güncel yapay zekâ/ajan teknolojilerinin şirketlerdeki karşılığını görmek amacıyla Türkiye'den **Hepsiburada, N11, Yemeksepeti, Getir, Pegasus ve THY** incelenmiştir[cite: 99]. Yapılan kontrolde bu listeden öne çıkan entegrasyonun **THY (Turkish Airlines)** tarafında olduğu gözlemlenmiştir[cite: 99].

## 2. Global Şirket İncelemesi (Chrome DevTools)
İnceleme, **Chrome DevTools → Application → WebMCP → Available Tools** üzerinden 10 global şirketin ana sayfa, arama ve ürün/kategori sayfalarında birebir kontrol edilerek yapılmıştır[cite: 104, 105, 106, 107, 109].

| Şirket / Sayfa | Gözlemlenen Araç Sayısı | Öne Çıkan Gözlem |
| :--- | :--- | :--- |
| ASUS | 7 Araç | `asus_product_search`, `asus_productLine`, `get_product_Price` ve ürün/model filtreleme detayları[cite: 105, 110] |
| NETGEAR (Arama Sayfası) | 5 Araç | Arama sayfasında 5 araç gözlendi[cite: 108, 110] |
| OpenAI | 5 Araç | İncelenen sayfada 5 araç tespit edildi[cite: 108, 110] |
| NETGEAR (Ana Sayfa) | 3 Araç | Ana sayfada 3 araç gözlendi[cite: 108, 110] |
| IKEA | 2 Araç | Ana sayfada `listing_open_product_comparison` ve `listing_search`; ürün sayfasında `get_current_product`[cite: 106, 110] |
| Target | 2 Araç | Ana sayfada `search_products`; ürün sayfasında arama/filtreleme işlevleri[cite: 107, 110] |
| Amazon | 0 Araç | İncelenen ana sayfa ve arama sayfasında araç görülmedi[cite: 109, 110] |
| eBay | 0 Araç | İncelenen ana sayfa ve kategori sayfasında araç görülmedi[cite: 109, 110] |
| Walmart | 0 Araç | Kontrol edilen sayfada araç tespit edilmedi[cite: 109, 110] |
| Shopify | 0 Araç | Kontrol edilen sayfada araç tespit edilmedi[cite: 109, 110] |
| Microsoft | 0 Araç | Kontrol edilen sayfada araç tespit edilmedi[cite: 109, 110] |

## 3. Sınırlar ve Değerlendirme
- WebMCP henüz tüm sitelerde standartlaşmış değildir; benimseme erken aşamadadır ve araç sayısı aynı sitede sayfa türüne göre değişebilir[cite: 108, 111, 113].
- Sonuçlar yalnızca kontrol edilen sayfalardaki anlık gözlemleri kapsar[cite: 109, 111].
