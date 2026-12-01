# D17 · Pilot takliflari: admin panel

Standart: [D17 — Retrospektiva va standartni yangilash](../../D17-retro-va-standartni-yangilash.md). Misol loyiha: [Test Platformasi](index.md).

Test Platformasining admin paneli (`test-uzedu` repozitoriysi) standartning birinchi amaliy sinovi (pilot) bo'ldi: 2026-11-13 dan 2026-11-30 gacha [D11](../../D11-dasturchilar-qoidalari.md)–[D14](../../D14-release-va-deploy.md) bo'yicha ishlandi. Avtomatik tekshiruvlar, testlar, ekran holatlari va release tartibi kiritildi. Pilotda topilgan, boshqa loyihalarga ham tegishli fikrlar quyida [D17](../../D17-retro-va-standartni-yangilash.md) dagi 5.4-shablon bo'yicha yozilgan. "Doc egasining qarori" va "Kiritildi" qatorlarini doc egasi to'ldiradi.

Faqat shu loyihaga tegishli narsalar bu yerga kirmagan: ular loyihaning o'z hujjatlarida qoldi.

## T-01. Platformaga bog'lanmagan pipeline talabi

```
Taklif: Platformaga bog'lanmagan pipeline talabi   Doc: D11 (14-qoida, 4.1), D13 (7-qoida)   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: Standart GitLab'ni nazarda tutadi ("Pipelines must succeed", .gitlab/merge_request_templates). Pilotda kod GitHub'da,
        GitLab esa faqat deploy uchun ishlatiladi va uni boshqa jamoa yuritadi. Qoidani so'zma-so'z bajarib bo'lmadi:
        tekshiruvlar GitHub Actions'ga, MR shabloni .github/pull_request_template.md ga qo'yildi.
Taklif: Qoida natija bilan yoziladi: "har MR/PR'da pipeline yuradi; qizil pipeline bilan merge qilinmaydi; MR/PR shabloni repoda turadi".
        GitLab va GitHub'dagi sozlama nomlari faqat misol sifatida beriladi.
Nega standartga: Jamoalar turli platformada ishlaydi; platformaga bog'langan qoida birinchi loyihadayoq "bizga tegishli emas" bo'lib qoladi.
Doc egasining qarori:
Kiritildi:
```

## T-02. Merge'ni tizim taqiqlay olmasa nima qilinadi

```
Taklif: Branch protection bo'lmasa — muqobil   Doc: D11 (14-qoida), D13 (7-qoida)   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: D11-14 va D13-7 "qizil pipeline bilan merge'ni tizim taqiqlaydi" deydi. GitHub'ning bepul planida private repo uchun
        branch protection (rulesets) ishlamaydi. Pilotda o'rniga intizom ishlatildi: har o'zgarish PR orqali, merge faqat CI yashil
        bo'lganda; 40 dan ortiq PR shu tartibda o'tdi.
Taklif: Qoidaga istisno qo'shiladi: tizim taqiqlay olmasa (bepul plan, admin huquqi yo'q), intizom qoidasi loyiha CLAUDE.md/README'siga
        yoziladi va retroda "qizil CI bilan merge bo'ldimi" tekshiriladi; imkon paydo bo'lishi bilan tizim sozlamasi yoqiladi.
Nega standartga: Kichik loyihalar ko'pincha bepul planda ishlaydi; talabni bajarib bo'lmasa, u e'tiborsiz qoladi.
Doc egasining qarori:
Kiritildi:
```

## T-03. Task kaliti va qo'lda bog'lash yetadi

```
Taklif: Tracker integratsiyasi shart emas   Doc: D11 (branch va MR qoidalari)   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: Jira va GitHub integratsiyasini ulab bo'lmadi (private repo, admin huquqi yo'q). Pilotda task kaliti branch nomida
        (fix/MTEST-123-...) va PR sarlavhasida yozildi, ikki tomonlama havola qo'lda qo'yildi: PR'ning "Task" bo'limida task havolasi,
        taskda esa PR havolasi (Link → Web link).
Taklif: D11 integratsiyani shart qilmaydi: kalit branch nomida va MR sarlavhasida bo'lishi va ikki tomonlama havola yetadi.
        Integratsiya keyin ulansa, shu kalit bo'yicha o'zi bog'laydi.
Nega standartga: Integratsiya har jamoada bor emas; kalit qoidasi esa har qanday vositada ishlaydi.
Doc egasining qarori:
Kiritildi:
```

## T-04. Qayta yuklanishda skeleton emas, progress bar

```
Taklif: Birinchi yuklanish va qayta yuklanish farqlanadi   Doc: D12 (B. Ekran holatlari, "Yuklanmoqda")   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: "Yuklanmoqda" qatori faqat skeletonni aytadi. Pilotda skeleton qayta yuklanishda ham chiqdi: filtr yoki sahifa
        almashganda jadval "Data 1 → Skeleton → Data 2" bo'lib sakradi.
Taklif: Birinchi yuklanishda (ko'rsatadigan narsa yo'q) — skeleton. Ma'lumot ko'rinib turganda qayta yuklash (filtr, sahifa,
        saralash) — eski ma'lumot joyida qoladi, blok ustida ingichka progress bar chiqadi va javob kelganda so'nadi. Ikkalasida ham
        300 ms dan qisqa yuklanishda hech narsa ko'rsatilmaydi. 300 ms [b.q.] pilotda tasdiqlandi: tez javobda miltillash yo'q.
Nega standartga: Har qanday jadval va ro'yxatda takrorlanadi; sakrash foydalanuvchini adashtiradi.
Doc egasining qarori:
Kiritildi:
```

## T-05. Eskirgan ma'lumotda amal bajarilmaydi

```
Taklif: Yangi qoida: eskirgan ma'lumotda amal yo'q   Doc: D12 (B yoki D bo'limi), 5.2-checklist   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: Qayta yuklanish paytida javob kelgan zahoti qator kursor ostida almashadi va bosish boshqa yozuvga tushadi;
        o'chirishda bu tuzatib bo'lmaydigan xato. Kech kelgan eski javob yangi natijani bosib ketishi ham uchradi.
Taklif: Qayta yuklanish paytida eski qatorlar darhol bosilmaydigan bo'ladi, yuklanish belgisi bilan birga xiralashadi, qatorga
        bog'langan menyu yopiladi. Filtr, qidiruv va sahifalash bloklanmaydi: yangi so'rov eskisini bekor qiladi, kech kelgan
        eski javob yangi natijani bosib ketmaydi. 5.2-checklistga: "Qayta yuklashda jadval sakramaydi; yangilanayotgan qatorni
        bosib bo'lmaydi."
Nega standartga: Har bir ro'yxatli ekranda bir xil xavf; qoida bo'lmasa, uni har jamoa o'z xatosidan o'rganadi.
Doc egasining qarori:
Kiritildi:
```

## T-06. Ranglar qoidasi avtomatik tekshiriladi

```
Taklif: Tokenlardan tashqaridagi rang lint'da ushlanadi   Doc: D12 (ranglar va tokenlar), D11 (avtomatik tekshiruvlar)   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: "Ranglar faqat tokenlardan" qoidasi qo'lda saqlanmadi: pilot boshida loyihada ~170 ta qattiq yozilgan hex rang bor edi
        (feature fayllarida 100 ta, umumiy va global stillarda ~70 ta). Ular tokenlarga ko'chirilgach, takrorlanmasligi uchun
        lint'ga oddiy skript qo'shildi: hex faqat token e'lon qilinadigan fayllarda bo'lishi mumkin.
Taklif: Qoidaga tekshiruv qo'shiladi: tokenlardan tashqaridagi rang (hex) lint yoki CI'da xato beradi. Tailwind v4'da tokenlar
        `@theme static` bilan e'lon qilinadi: aks holda komponent stilidagi var(--color-…) uchun o'zgaruvchi CSS'ga chiqmay qoladi.
Nega standartga: Tekshiruvsiz qoida vaqt o'tib buziladi; dark mode va brending o'zgarishi esa faqat tokenlar bilan ishlaydi.
Doc egasining qarori:
Kiritildi:
```

## T-07. Windows'dagi Vitest tuzog'i

```
Taklif: "Ma'lum tuzoqlar" jadvaliga qator   Doc: D13 (16-qoida, ma'lum tuzoqlar)   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: Windows'da terminal yo'lni kichik harfli c:\… bilan bersa, Vitest modulni ikki marta yuklaydi va hamma spec
        "failed to find the runner" bilan yiqiladi. Sababini topish vaqt oldi; git hook'lar C:/ dan ishlagani uchun ularda xato yo'q.
Taklif: Jadvalga qator: belgi — barcha suite'lar "failed to find the runner"; sabab — kichik harfli c:\ yo'l; yechim — testlarni
        C:\ dan ishga tushirish (bash'da cd "$(git rev-parse --show-toplevel)").
Nega standartga: Jamoalar Windows'da ishlaydi va Vitest Angular'ning standart test vositasi.
Doc egasining qarori:
Kiritildi:
```

## T-08. Admin panel — jadvallar uchun misol

```
Taklif: D12 D bo'limi misoli admin paneldan   Doc: D12 (D. Jadvallar va ro'yxatlar), misol loyiha   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: Misol loyihadagi UI hujjatida "Admin panel bu repoda yo'q, shuning uchun jadval standarti bu yerda to'liq
        ko'rsatilmaydi" deyilgan. Pilotda admin panelning jadval qo'llanmasi (docs/table-guidelines.md) yozildi: filtrlar, holatlar,
        saralash va sahifaning URL'da saqlanishi, umumiy jadval komponentlari.
Taklif: D12 D bo'limining misoli admin panel repozitoriysidan to'ldiriladi (test-uzedu, docs/table-guidelines.md).
Nega standartga: D bo'limi hozir misolsiz; real va ishlayotgan jadval qo'llanmasi bor.
Doc egasining qarori:
Kiritildi:
```

## T-09. Topilgan xatolar bilan nima qilinadi

```
Taklif: Test topgan xatoni qaerda tuzatish   Doc: D13 (yangi qoida yoki 2-qoidaga izoh)   Kim taklif qildi: pilot jamoasi, test-uzedu
Muammo: Pilotda E2E va unit testlar o'ttizga yaqin ilova xatosini topdi. Hammasini shu taskda tuzatish task hajmini oshirardi,
        hammasini keyinga qoldirish esa ularni yo'qotardi.
Taklif: Test topgan xato: taskning qamroviga kirsa va kichik bo'lsa — shu taskda, avval yiqiladigan test bilan tuzatiladi.
        Qaror (egasi), backend yoki yangi UI holati talab qilsa — task bo'lib backlog'ga yoziladi, testi esa sababi bilan skip qilinadi.
Nega standartga: Test yozish boshlangan har loyihada shu savol chiqadi; javobsiz qolsa, xatolar yo tasklarni cho'zadi, yo yo'qoladi.
Doc egasining qarori:
Kiritildi:
```

---

Egasi: PM · Oxirgi yangilangan: 2026-11-30 · Keyingi ko'rib chiqish: pilot retrosida ([ish rejasi](../../ish-rejasi.md), 4-faza)
