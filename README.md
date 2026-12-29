# Türkçe RAG Değerlendirme Seti (60 Soru) — Arf AI

Bu depo, **[Arf AI](https://arflabs.com.tr)** platformunun Türkçe bilgi erişim motorunu (`BM25 + 3-gram + RRF + eş anlamlı sorgu genişletme`) klasik anahtar kelime tabanlı arama (`Plain Keyword Baseline`) ile **şeffaf ve tekrar üretilebilir** biçimde kıyaslamak için yayımlanan açık değerlendirme veri setini içerir.

## Genel Sonuçlar (1.487 Parça · 60 Soru)

| Motor | Recall@1 | Recall@3 | Recall@5 | MRR | Ort. Süre | p95 Süre |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Plain Keyword Baseline | %91.7 | %95.0 | %95.0 | 0.931 | 1.51 ms | 3.71 ms |
| **Arf AI Hybrid RAG** | **%96.7** | **%100.0** | **%100.0** | **0.983** | **1.98 ms** | **3.65 ms** |

## Kategori Bazlı Kıyaslama

| Kategori | Soru | Baseline R@1 | Arf AI R@1 | Baseline R@5 | Arf AI R@5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Hukuk & TCK | 14 | %92.9 | **%100.0** | %92.9 | **%100.0** |
| Eş Anlamlı Hukuk | 6 | %66.7 | **%83.3** | %100.0 | **%100.0** |
| Tarih & Cumhuriyet | 10 | %90.0 | **%100.0** | %90.0 | **%100.0** |
| Coğrafya & 81 İl | 12 | %91.7 | %91.7 | %91.7 | **%100.0** |
| Türkçe & TDK | 6 | %100.0 | %100.0 | %100.0 | %100.0 |
| Eğitim & Sınavlar | 6 | %100.0 | %100.0 | %100.0 | %100.0 |
| Teknoloji & Pardus | 3 | %100.0 | %100.0 | %100.0 | %100.0 |
| Bilim Tarihi | 3 | %100.0 | %100.0 | %100.0 | %100.0 |

## Öne Çıkan İyileştirme Vakaları

| ID | Soru | Baseline | Arf AI | İlk Eşleşme |
| :--- | :--- | :---: | :---: | :--- |
| `q03` | siber saldırı ve dijital suçlar kanunu | Sıra 2 | **Sıra 1** | E-Devlet (Türkiye) (3.05 ms) |
| `q07` | hırsızlık suçu cezası | Kaçırdı | **Sıra 1** | Madde 142 — Nitelikli hırsızlık (1.47 ms) |
| `q19` | veri ihlali ve dijital mahremiyet koruması | Sıra 3 | **Sıra 1** | Kişisel veri (1.61 ms) |
| `q21` | Atatürk İlkeleri nelerdir? | Kaçırdı | **Sıra 1** | Atatürk İlkeleri (0.86 ms) |
| `q33` | İstanbul nüfusu ve ilçeleri | Kaçırdı | **Sıra 2** | Balıkesir'in ilçeleri (0.45 ms) |

> **Bilimsel dürüstlük notu:** `q33` (“İstanbul nüfusu ve ilçeleri”) sorusunda doğru anahtar kelime eşleşmesi 2. sırada gelmiştir; gelecek sürümde başlık ağırlıklandırması (title-boost) ve yoğun vektör reranking katmanıyla Sıra 1 isabetinin artırılması hedeflenmektedir.

## Dosyalar

- [`data/turkish-eval.json`](data/turkish-eval.json) — 60 Türkçe soru ve beklenen anahtar kelimeler
- [`data/latest-results.json`](data/latest-results.json) — Baseline ve Arf AI Hybrid RAG ölçüm çıktıları

## Lisans

Bu veri seti **MIT Lisansı** ile paylaşılmaktadır. © 2026 [Arf Labs](https://arflabs.com.tr) — [Can Tezcan](https://cantezcan.com.tr).
