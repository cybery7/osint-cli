# osint-cli

[![CI & Security Scan](https://github.com/Aliakbar4k/osint-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/Aliakbar4k/osint-cli/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](./LICENSE)

Linux va Windows terminali uchun yengil **OSINT CLI** vositasi (ta'lim va defensive security maqsadida).

---

## Imkoniyatlari

| Buyruq | Vazifasi |
| :--- | :--- |
| **`ip`** | Public IP manzil, davlat, shahar, ISP va ASN ma'lumotini ko'rsatadi (`ipapi.co` orqali). |
| **`username`** | Berilgan username 15 ta mashhur platformada (GitHub, GitLab, Instagram, Telegram, YouTube va b.) ochiq mavjudligini tekshiradi. |
| **`phone`** | Telefon raqamining davlati, formati va operatorini offline bazadan (`libphonenumber`) aniqlaydi. |

---

## O'rnatish

```bash
git clone https://github.com/Aliakbar4k/osint-cli.git
cd osint-cli
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

---

## Foydalanish

```bash
# O'z public IP manzilingizni ko'rish
python3 main.py ip

# Username qidirish
python3 main.py username john_doe

# Telefon raqami haqida ma'lumot
python3 main.py phone +998901234567
```

Linux/macOS'da global buyruq sifatida ishlatish (ixtiyoriy):

```bash
chmod +x main.py
sudo ln -s "$(pwd)/main.py" /usr/local/bin/osint-cli
osint-cli ip
```

---

## Muhim eslatma

Bu vosita faqat **ochiq (public)** ma'lumotlar bilan ishlaydi:
- `phone` buyrug'i raqamni jismoniy kuzatmaydi — faqat davlat kodi va operator nomini offline bazadan aniqlaydi.
- `username` buyrug'i faqat profil sahifasi mavjudligini (HTTP status kod orqali) tekshiradi, hech qanday shaxsiy ma'lumot yig'maydi.
- `ip` buyrug'i faqat dasturni ishga tushirgan kompyuterning o'z public IP manzilini ko'rsatadi.

Xavfsizlik bo'yicha hisobot berish uchun [SECURITY.md](./SECURITY.md) fayliga qarang.

---

## Litsenziya

[MIT](./LICENSE)
