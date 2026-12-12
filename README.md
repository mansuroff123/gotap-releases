# GoTap Qurilish — kassa dasturi

Qurilish mollari do‘koni uchun kassa: nasiya daftari, ombor, usta narxi va smena hisoboti.
Bu repoda faqat tayyor o‘rnatish fayllari turadi.

**Sayt:** https://gotap-landing-seven.vercel.app
**Boshqaruv paneli:** https://gotap-seven.vercel.app

## Yuklab olish

[Eng so‘nggi versiya →](https://github.com/mansuroff123/gotap-releases/releases/latest)

| Qurilma | Fayl |
|---|---|
| Android planshet (8+) | [GoTap-Qurilish.apk](https://github.com/mansuroff123/gotap-releases/releases/latest/download/GoTap-Qurilish.apk) |
| Windows 10 / 11 | [GoTap-Qurilish-Windows.zip](https://github.com/mansuroff123/gotap-releases/releases/latest/download/GoTap-Qurilish-Windows.zip) |

## O‘rnatish

1. Boshqaruv panelida ro‘yxatdan o‘ting → **Kassalar** → 6 xonali ulash kodini oling.
2. **Android:** APK ni oching, "noma’lum manbalar"ga ruxsat bering.
   **Windows:** ZIP ni oching, `gotap_pos.exe` ni ishga tushiring. "Windows protected your PC" chiqsa — *More info → Run anyway*.
3. Kassaga ulash kodini kiriting.

## Xavfsizlik

Faylni faqat shu repodan yoki rasmiy saytdan yuklab oling. Har bir versiyada `SHA256SUMS.txt` bor:

```
# Windows PowerShell
Get-FileHash .\GoTap-Qurilish.apk -Algorithm SHA256
```

Natija `SHA256SUMS.txt` dagi qiymat bilan bir xil bo‘lishi kerak.

---

# GoTap Стройка — кассовая программа

Касса для магазина стройматериалов. В этом репозитории — только установочные файлы.
Скачать: [последняя версия](https://github.com/mansuroff123/gotap-releases/releases/latest). Проверка подлинности — по `SHA256SUMS.txt`.
