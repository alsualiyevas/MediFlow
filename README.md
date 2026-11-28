# MediFlow

**Ləğv olunan həkim vaxtını baş tutmuş qəbula çevirir.**

MediFlow Bakıdakı özəl stomatoloji klinikalar üçün sadə moduldur. Qəbul son dəqiqə ləğv olunanda boşalan həkim vaxtını gözləmə siyahısındakı uyğun pasiyentə təklif edir, həkim təsdiqləyir və adi prosesdən əlavə baş tutmuş qəbulu ölçür.

> Bu repozitoriya **MVP prototipidir**. Bütün pasiyent adları və məlumatlar sintetikdir. Real pasiyent məlumatı daxil etməyin.

![Cədvəl](docs/screenshot-schedule.png)

## Problem

- Son dəqiqə ləğvlər həkimin vaxtını boş qoyur, klinika isə gəlir itirir.
- Bakıdakı bir klinikada apardığımız sorğuya görə orta həftəlik göstərici 30–40 ləğvdir (1 klinika, şifahi rəy, ölçülmüş statistika deyil).
- Eyni vaxtda müalicəsi hazır, amma tarixi olmayan pasiyent var. Onları tez birləşdirən sistem yoxdur.

## Necə işləyir

1. Pasiyent qəbulu ləğv edir və vaxt boşalır.
2. Sistem gözləmə siyahısındakı namizədləri yoxlayır. Qaydalar:
   - müalicə müddəti boşalan vaxta sığır;
   - laboratoriya işi hazırdır;
   - həkim təsdiqi var;
   - pasiyentin razılığı var;
   - pasiyent vaxta çata bilir (yol vaxtı).
3. Uyğunsuz namizədlərin səbəbi göstərilir (izah olunan uyğunlaşdırma).
4. Uyğun namizədlər etibarlılıq balına görə sıralanır: `bal = 100 − 20 × keçmiş gəlməmə`. Bərabər uyğunluqda yüksək bal irəli düşür.
5. Seçilən pasiyentə diaqnozsuz WhatsApp təklifi hazırlanır (bu MVP-də yalnız mətn kimi göstərilir, real mesaj göndərilmir).
6. Pasiyent razılaşandan sonra **həkim təsdiqləyir**.
7. Hesabat yalnız təsdiqdən sonra əlavə qəbulu sayır.

## İşə salmaq

Quraşdırma lazım deyil. `index.html` faylını brauzerdə açın.

GitHub Pages ilə yayımlamaq üçün: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.

Məlumat brauzerin `localStorage`-ında saxlanır. Demonu başdan başlamaq üçün **Hesabat → Demonu sıfırla** düyməsini basın.

## Demo ssenarisi

Demo saatı 14:20-dir.

1. **Cədvəl** bölməsində 15:00 qəbulunda "Pasiyent Y ləğv etdi" düyməsini basın.
2. Pasiyent C seçilir (40 dəq, hazır, bal 100). A (laboratoriya işi gəlməyib) və B (müalicə 60 dəq) kənarlaşır.
3. "Pasiyent BƏLİ dedi" basın.
4. **Həkim təsdiqi** bölməsində "Təsdiqlə" basın.
5. **Hesabat** bölməsində 1 əlavə qəbul, 40 dəq və təxmini gəlir görünür.

![Hesabat](docs/screenshot-report.png)

## Biznes modeli (təklif olunan)

Filial üzrə aylıq SaaS paketləri. Qiymətlər ilk klinikalarla dəqiqləşəcək.

| Paket | Qiymət | Həkim |
| --- | --- | --- |
| Başlanğıc | 49 AZN/ay | 1 |
| Standart | 99 AZN/ay | 3-ə qədər |
| Klinika | 199 AZN/ay | 10-a qədər |

Bir əlavə qəbul klinikaya təxminən 35 AZN xalis gəlir gətirir (təxmini). Ən kiçik paket ayda 2 əlavə qəbulla ödənir.

## Bu MVP-də olmayanlar

- real WhatsApp inteqrasiyası;
- server və ortaq verilənlər bazası (məlumat yalnız brauzerdədir);
- gəlməmə proqnozu (ML) və risk səviyyəsinə görə xatırlatma;
- başqa həkimə yönləndirmə;
- klinikanın mövcud sistemləri ilə inteqrasiya.

Bunlar sonrakı mərhələ üçün planlaşdırılıb və pilotdan sonra qərar veriləcək.

## Komanda Zəngəzur

- Alsu Əliyeva, İdea Developer
- Sevinc Pirmuradova, Product Strategist
- Toğrul Mehdiyev, Project Manager
- Ülkər Kazımova, AI Engineer
