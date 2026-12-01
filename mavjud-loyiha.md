# Mavjud loyihani standartga o'tkazish (AI agent bilan)

## 1. Maqsad

Ishlab turgan loyihani standartga bosqichma-bosqich moslashtirish: avval kamchiliklar ro'yxati tuziladi, keyin har bir band alohida task sifatida, testlar va review bilan yopiladi. Sahifada AI agent (masalan, Claude Code) uchun tayyor promptlar va ish tartibi bor. Ular admin panel pilotida sinalgan: [pilot takliflari](loyihalar/test-platformasi/D17-pilot-takliflari.md).

## 2. Kim uchun va qachon

- **Tech lead yoki loyiha dasturchisi** — loyiha allaqachon ishlab turibdi, lekin [D11](D11-dasturchilar-qoidalari.md)–[D14](D14-release-va-deploy.md) talablarining bir qismi yo'q: testlar, CI, format, release tartibi, ekran holatlari.
- Yangi loyiha uchun bu sahifa emas, [boshlash to'plami](boshlash-toplami/index.md) ishlatiladi.

## 3. Qoidalar

1. **Avval reja, keyin kod.** Birinchi sessiyada agent faqat tahlil qiladi va repoga `docs/standart-todo.md` yozadi. *Nega:* reja bo'lmasa, refactoring tartibsiz boshlanadi va xavfsizlik to'ri (testlar, CI) eng oxiriga qoladi.
2. **Avval xavfsizlik to'ri.** Bandlar tartibi: CLAUDE.md, format, lint, tip tekshiruvi, testlar, CI; keyin refactoring va tuzatishlar; keyin release va regressiya. *Nega:* testsiz refactoring xatoni ko'rinmas qiladi.
3. **Bitta band — bitta Jira task — bitta branch — bitta PR** ([D11](D11-dasturchilar-qoidalari.md)). Bitta sessiyada bitta task. *Nega:* kontekst uzaygan sari agent sifati pasayadi, kichik PR'ni ko'rib chiqish oson.
4. **Odam qaror qiladi, agent bajaradi.** Push, PR ochish, merge, Jira task ochish, backend va deploy o'zgarishlari odam tomonidan qilinadi. Agent qaror talab qiladigan narsani o'zi hal qilmaydi: `TODO(<KEY>-NNN)` yozadi va task taklif qiladi.
5. **"Tayyor" — tekshiruvlar yashil bo'lganda.** Format, lint, tip tekshiruvi, build va testlar; yangi testlar [D13](D13-test-strategiyasi.md) dagi flaky qoidasi bo'yicha bir necha marta yuritiladi. Merge'dan keyin agent commit asosiy branch'da borligini o'zi tekshiradi.
6. **Agentga aytilgan doimiy tuzatish loyihaning CLAUDE.md (yoki AGENTS.md) fayliga yoziladi.** *Nega:* keyingi sessiya uni boshidan biladi, tuzatish ikkinchi marta aytilmaydi.
7. **Oxirida yopish.** Hamma bandlar yopilgach, `standart-todo.md` o'chiriladi, qolgan ishlar Jira'ga o'tadi va pilotdagi kabi standartga takliflar [D17](D17-retro-va-standartni-yangilash.md) shabloni bo'yicha yoziladi.

## 4. Shablon: promptlar

`<…>` dagi joylarni loyihaga moslab to'ldiring.

### 4.1. Birinchi sessiya: tahlil va reja

```text
Bu loyihani jamoamizning jarayon standartiga moslashtirmoqchiman.

Standart: https://utamuratov.github.io/loyiha-standarti/
(lokal nusxa bo'lsa: <standart repo yo'li>)
- Avval root doc va jarayon xaritasini, keyin D11, D12, D13, D14 ni o'qi.
- Birinchi pilot tajribasi: loyihalar/test-platformasi/D17-pilot-takliflari.
  Undagi saboqlarni hisobga ol.

Loyiha: <qisqa tavsif: nima qiladi, stack, mijozlar/muhitlar>
Jira loyihasi: <KEY>. Asosiy branch: <dev>, prod branch: <main>.
Remote'lar: <origin = ...; boshqa remote yoki CI/deploy fayllari bo'lsa, ularga tegilmaydi>.

Vazifa (bu sessiyada kod yozma, faqat tahlil va reja):
1. Repo'ni o'rgan: tuzilma, buyruqlar (build, lint, test), CI, testlar holati,
   format, git tarixi va branch'lar, hujjatlar, ma'lum tuzoqlar.
2. Loyihani standartning har bir talabiga solishtir: nima bor, nima yo'q,
   nima qisman. Har bir topilmaga fayl va qator havolasini qo'y.
3. Repo'ga docs/standart-todo.md yoz:
   - bosqichlar bo'yicha: avval xavfsizlik to'ri (CLAUDE.md, format, lint,
     tip tekshiruvi, unit va E2E testlar, CI), keyin refactoring va
     kamchiliklar, keyin release (SemVer, teg, release tartibi) va
     regressiya checklisti;
   - har band: muammo, nega muhim, qabul mezoni, taxminiy hajm (S/M/L);
   - kod ichida hal qilib bo'lmaydigan (backend, dizayn, qaror talab
     qiladigan) bandlarni alohida belgila.
4. CLAUDE.md bo'lmasa, qoralamasini taklif qil: loyiha, buyruqlar jadvali,
   tuzilma, konvensiyalar, git qoidalari, ma'lum tuzoqlar.
5. Oxirida qisqa xulosa ber: eng katta 5 ta xavf va birinchi 3 ta task
   uchun Jira title va description.

Qoidalar:
- Javoblar <til>. Kod, commit va identifikatorlar ingliz tilida.
- Jira description oddiy matnda (<Jira matn formati, masalan: wiki markup yo'q>).
- Taxmin qilma: noaniq joyni repo'dan tekshir, tekshirib bo'lmasa menga savol ber.
```

### 4.2. Keyingi sessiyalar: har bir task

```text
docs/standart-todo.md bo'yicha ishni davom ettiramiz. Tartib:

1. Keyingi bandni taklif qil va unga Jira title va description ber.
   Men Jira'da task ochib, kalitini yuboraman.
2. Yangi <dev> dan branch och: <tur>/<KEY>-NNN-qisqa-tavsif
   (tur: feat, fix, refactor, test, docs, chore).
3. Avval mavjud tuzilmani kengaytir. Yangi abstraksiya faqat mos keladigan
   narsa topilmasa qo'shiladi.
4. Xatoni tuzatishda avval yiqiladigan test yoz, keyin tuzat.
   Shu task doirasidagi oddiy tuzatishlar shu branch'da qilinadi.
   Qaror, backend yoki yangi UI holati talab qiladigan narsa uchun
   // TODO(<KEY>-NNN) yoziladi va alohida Jira task taklif qilinadi.
5. Commit'dan oldin hammasi yashil: format, lint, tip tekshiruvi, build,
   unit testlar. Oqim o'zgargan bo'lsa, E2E spec'ni D13 bo'yicha bir necha
   marta ketma-ket yurgiz; kodni vaqtincha buzib, test haqiqatan
   yiqilishini tekshir (mutatsiya); keyin butun E2E to'plamini yurgiz.
6. Commit'lar Conventional Commits formatida; ilova kodi, testlar va
   hujjatlar alohida commit'larda. AI atributsiyasi: <qo'shilsin / qo'shilmasin>.
7. Push'dan oldin mendan so'ra. Push'dan keyin compare havolasini,
   PR title'ni (<KEY>-NNN tur(scope): ...) va PR body'ni ber
   (PR shabloni bo'yicha, Task bo'limida Jira havolasi). PR'ni men ochaman.
8. "Merge bo'ldi" deganimda o'zing tekshir: commit origin/<dev> da bormi.
   Keyin <dev> ni pull qil, branch'ni o'chir va keyingi bandni taklif qil.
9. Backend'da turadigan narsa (tarjima kalitlari, sozlamalar, API
   o'zgarishi) kerak bo'lsa, faqat ro'yxatini ber, ularni men qo'shaman.
   CI va deploy fayllariga <tegilmaydi / tegish mumkin>.
10. Hamma bandlar yopilgach: standart-todo.md o'chiriladi, qolgan ishlar
    Jira'ga TODO(<KEY>-NNN) bilan o'tadi, versiya ko'tarilib teg qo'yiladi,
    tester uchun regressiya checklisti tayyorlanadi va standartga
    takliflar D17 shabloni bo'yicha yoziladi.
```

Loyiha frontend bo'lmasa (backend, mobil), 5-banddagi E2E o'rniga loyiha turiga mos integratsion testlar yoziladi.

## 5. Misol

Admin panel (`test-uzedu`) pilotida shu tartib bilan ishlandi: [pilot takliflari](loyihalar/test-platformasi/D17-pilot-takliflari.md). Natijada loyihada CLAUDE.md, avtomatik tekshiruvlar va CI, unit va E2E testlar, ekran holatlari, release tartibi va regressiya checklisti paydo bo'ldi; hal qilinmagan bandlar Jira'ga o'tdi.

## 6. Checklist: o'tkazish tugadimi

- [ ] Loyihada CLAUDE.md (yoki AGENTS.md) bor: buyruqlar, konvensiyalar, git qoidalari, ma'lum tuzoqlar.
- [ ] Format, lint, tip tekshiruvi va testlar lokal va CI'da yuradi, PR'da yashil bo'lishi talab qilinadi.
- [ ] Asosiy oqimlar E2E (yoki integratsion) testlar bilan qoplangan.
- [ ] Release tartibi yozilgan: versiya, teg, checklist, rollback ([D14](D14-release-va-deploy.md)).
- [ ] Tester uchun regressiya checklisti bor ([D13](D13-test-strategiyasi.md)).
- [ ] `standart-todo.md` yopilgan; ochiq qolgan har ish Jira'da, kodda `TODO(<KEY>-NNN)` bilan.
- [ ] Standartga takliflar [D17](D17-retro-va-standartni-yangilash.md) shabloni bo'yicha yozilgan.

## 7. Tez-tez uchraydigan xatolar

- **Testsiz refactoring.** Xavfsizlik to'ri keyinga qoldiriladi va refactoring xatolari stage'da topiladi.
- **Bitta katta PR.** Bir nechta band bitta branch'da qilinadi; review qilib bo'lmaydi, qaytarish qiyin.
- **"Merge bo'ldi" tekshirilmaydi.** PR aslida merge qilinmagan bo'lishi mumkin; agent asosiy branch'ni o'zi tekshirishi kerak.
- **Agent qaror qabul qiladi.** Backend, dizayn yoki biznes qarori talab qiladigan narsa kodda "o'zicha" hal qilinadi. To'g'risi — `TODO(<KEY>-NNN)` va Jira task.
- **Tuzatish CLAUDE.md ga yozilmaydi.** Har yangi sessiyada agent bir xil xatoni qaytaradi.

---

Egasi: Tech lead · Oxirgi yangilangan: 2026-12-01 · Keyingi ko'rib chiqish: ikkinchi loyiha shu tartib bilan o'tkazilgandan keyin
