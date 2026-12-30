# SplitFlow — Akıllı Grup Harcama & Borç Sadeleştirme Uygulaması

Grup içi ortak harcamaları **kuruş (integer) hassasiyetiyle** takip eden, karmaşık alacak/borç ağını **Greedy Min-Transfer** algoritmasıyla minimum ödeme sayısına indirgeyen ve sunucusuz olarak **URL hash** üzerinden paylaşılabilen TypeScript web uygulaması.

**Canlı Demo:** [https://atakan1910.github.io/SplitFlow/](https://atakan1910.github.io/SplitFlow/)

---

## Öne Çıkan Özellikler

- **Sıfır Kayan Nokta (Floating-Point) Hatası:** Tüm tutar ve bahşiş hesaplamaları tam sayı kuruş (`amountInKurus`, `tipInKurus`) üzerinden yürütülür (`src/utils/currency.ts`).
- **Minimum Transfer Borç Sadeleştirme:** Her katılımcının net bakiyesi hesaplanır; en yüksek borçlu ile en yüksek alacaklı eşleştirilerek grup içindeki toplam transfer sayısı en aza indirilir (`src/utils/debtSimplifier.ts`).
- **Sunucusuz URL State Paylaşımı:** Grup verisi `TextEncoder` (UTF-8) + Base64 kodlamasıyla `#data=...` URL hash'ine dönüştürülerek tek linkle paylaşılır (`src/utils/urlState.ts`).
- **Çoklu Grup, KPI Kartları & Bakiye Grafiği:** Grup seçimi, katılımcı yönetimi, özet KPI kartları (`KpiCards.tsx`), görsel bakiye grafiği (`BalanceBarChart.tsx`) ve dışa aktarma desteği (`exportUtils.ts`).

## Teknoloji Yığını

- **React 19** & **TypeScript**
- **Vite 8** & **Tailwind CSS v4**
- **Lucide React** (İkon seti)
- **Oxlint** (Hızlı statik kod analizi)

## Kurulum ve Çalıştırma

```bash
npm install
npm run dev
```

### Doğrulama Komutları

```bash
npm run lint
npm run build
```
