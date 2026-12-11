# StudySprint

Arkadaşlarınla aynı odada, aynı sayaçla ders çalışabildiğin bir web uygulaması.

Oda açıyorsun, süreyi ve hedefini giriyorsun (mesela 40 dakika, 30 soru), linki arkadaşlarına atıyorsun. Herkes "Hazır"a basınca 3-2-1 geri sayımıyla seans herkeste aynı anda başlıyor. Süre bitince herkes ne kadar iş çıkardığını giriyor, sonuçlar grafikle karşılaştırmalı olarak çıkıyor.

**Canlı:** https://study-sprint-black.vercel.app

## Neler var

- Paylaşılabilir oda linki, istersen oda şifresi
- Katılımcıların durumu anlık görünüyor (bekliyor / hazır / düştü)
- Oda sahibi süreyi uzatabiliyor, birini odadan çıkarabiliyor, seansı erken başlatıp bitirebiliyor
- Seans sırasında lo-fi, beyaz gürültü ve doğa sesleri, kısa not alanı, "dikkatim dağıldı" sayacı
- Uzun seanslarda mola / su hatırlatması
- Seans sonunda kişi bazlı sonuçlar, grup ortalaması ve grafikler
- Seri (streak), rozetler ve anonim katılım modu

## Kullandıklarım

- **Frontend:** React, TypeScript, Vite, Tailwind, Recharts
- **Backend:** Node.js, Express, Socket.IO
- **Veritabanı:** PostgreSQL (Supabase) + Prisma
- **Yayın:** Frontend Vercel'de, Socket.IO sunucusu ayrı çalışıyor (Vercel WebSocket desteklemediği için)

Repo npm workspaces ile bölünmüş durumda: `client/`, `server/` ve ikisinin ortak kullandığı tipler.

## Kendi bilgisayarında çalıştırmak için

Node.js 20+ lazım.

```bash
git clone https://github.com/77mete/StudySprint.git
cd StudySprint
npm install
cp .env.example .env   # içindeki değerleri doldur
```

Sonra:

```bash
npm run dev                                   # istemci
npm run build:server && npm run start:server  # sunucu
```

`.env.example` içinde her değişkenin ne işe yaradığı yazıyor.
