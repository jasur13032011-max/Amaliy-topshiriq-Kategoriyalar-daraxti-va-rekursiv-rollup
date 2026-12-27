# Amaliy-topshiriq-Kategoriyalar-daraxti-va-rekursiv-rollup
[kategoriyalar_daraxti.sql](https://github.com/user-attachments/files/36885054/kategoriyalar_daraxti.sql)
-- ============================================================================
-- AMALIY TOPSHIRIQ: KATEGORIYALAR DARAXTI VA REKURSIV ROLLUP (PostgreSQL 14+)
-- ============================================================================

DROP TABLE IF EXISTS kategoriyalar;

-- 1. Jadval yaratish (id, nomi, ota_id o'ziga REFERENCES, mahsulot_soni)
CREATE TABLE kategoriyalar (
    id            INT PRIMARY KEY,
    nomi          VARCHAR(100) NOT NULL,
    ota_id        INT NULL REFERENCES kategoriyalar(id),
    mahsulot_soni INT NOT NULL DEFAULT 0 CHECK (mahsulot_soni >= 0)
);

-- 2. Ma'lumotlarni kiritish: 14 ta tugun (>= 12), 4 daraja chuqurlik, 2 ta ildiz (ota_id IS NULL)
INSERT INTO kategoriyalar (id, nomi, ota_id, mahsulot_soni) VALUES
-- ==================== 1-ILDIZ: ELEKTRONIKA (id = 1) ====================
(1,  'Elektronika',              NULL,  5),   -- Daraja 1 (Ildiz)
(2,  'Telefonlar va gadjetlar',     1, 10),   -- Daraja 2
(3,  'Noutbuklar va kompyuterlar',  1,  8),   -- Daraja 2
(4,  'Smartfonlar',                 2, 45),   -- Daraja 3
(5,  'Aqlli soatlar',               2, 20),   -- Daraja 3
(6,  'O''yin noutbuklari',          3, 15),   -- Daraja 3
(7,  'Ultrabuklar',                 3, 12),   -- Daraja 3
(8,  'Flagman smartfonlar',         4, 30),   -- Daraja 4 (Eng chuqur barg)
(9,  'Byudjet smartfonlar',         4, 25),   -- Daraja 4 (Eng chuqur barg)

-- ==================== 2-ILDIZ: KIYIM-KECHAK (id = 10) ====================
(10, 'Kiyim-kechak',             NULL,  4),   -- Daraja 1 (Ildiz)
(11, 'Erkaklar kiyimi',            10, 14),   -- Daraja 2
(12, 'Ayollar kiyimi',             10, 18),   -- Daraja 2
(13, 'Oyoq kiyimlar',              11, 22),   -- Daraja 3
(14, 'Krossovkalar',               13, 35);   -- Daraja 4 (Eng chuqur barg)

-- ============================================================================
-- 1-SO'ROV: BUTUN DARAXTNI CHEKINISH (repeat) VA TO'LIQ YO'L BILAN CHIQARISH
-- ============================================================================
-- Saralash ARRAY yo'l (yol_idlar) ustuni bo'yicha bajariladi, shu bois har bir
-- ota tugundan so'ng darhol uning barcha avlodlari iyerarxik tartibda chiqadi.
WITH RECURSIVE daraxt AS (
    -- Baza (ildiz tugunlar)
    SELECT
        id,
        nomi,
        ota_id,
        mahsulot_soni,
        1 AS daraja,
        nomi::TEXT AS toliq_yol,
        ARRAY[id] AS yol_idlar
    FROM kategoriyalar
    WHERE ota_id IS NULL

    UNION ALL

    -- Rekursiv qadam (pastga yurish: k.ota_id = d.id)
    SELECT
        k.id,
        k.nomi,
        k.ota_id,
        k.mahsulot_soni,
        d.daraja + 1 AS daraja,
        d.toliq_yol || ' > ' || k.nomi AS toliq_yol,
        d.yol_idlar || k.id AS yol_idlar
    FROM kategoriyalar k
    JOIN daraxt d ON k.ota_id = d.id
)
SELECT
    id,
    daraja,
    REPEAT('    ', daraja - 1) || nomi AS daraxt_korinishi,
    toliq_yol,
    mahsulot_soni
FROM daraxt
ORDER BY yol_idlar;

-- ============================================================================
-- 2-SO'ROV: IXTIYORIY TUGUN OSTIDAGI BUTUN SHOX (Masalan: id = 2)
-- ============================================================================
WITH RECURSIVE shox AS (
    SELECT
        id,
        nomi,
        ota_id,
        mahsulot_soni,
        1 AS nisbiy_daraja,
        nomi::TEXT AS shox_yoli,
        ARRAY[id] AS yol_idlar
    FROM kategoriyalar
    WHERE id = 2  -- Ixtiyoriy tugun (:n = 2, 'Telefonlar va gadjetlar')

    UNION ALL

    SELECT
        k.id,
        k.nomi,
        k.ota_id,
        k.mahsulot_soni,
        s.nisbiy_daraja + 1,
        s.shox_yoli || ' > ' || k.nomi,
        s.yol_idlar || k.id
    FROM kategoriyalar k
    JOIN shox s ON k.ota_id = s.id
)
SELECT
    id,
    nisbiy_daraja,
    REPEAT('    ', nisbiy_daraja - 1) || nomi AS shox_daraxti,
    shox_yoli,
    mahsulot_soni
FROM shox
ORDER BY yol_idlar;

-- ============================================================================
-- 3-SO'ROV: BARGDAN ILDIZGACHA TESKARI ZANJIR (Masalan: id = 8 'Flagman smartfonlar')
-- ============================================================================
/*
IZOH (4-talab):
Pastga yurish (ildiz -> barg) va yuqoriga yurish (barg -> ildiz) o'rtasidagi mantiqiy farq
FAQAT JOIN shartida:
  - Pastga yurishda:   k.ota_id = cte.id  (jadvaldagi bolalarni joriy tugunga ulaymiz)
  - Yuqoriga yurishda: k.id = cte.ota_id  (jadvaldagi ota tugunni joriy tugunga ulaymiz)
*/
WITH RECURSIVE teskari_zanjir AS (
    SELECT
        id,
        nomi,
        ota_id,
        1 AS qadam
    FROM kategoriyalar
    WHERE id = 8  -- Barg tugun ('Flagman smartfonlar')

    UNION ALL

    SELECT
        k.id,
        k.nomi,
        k.ota_id,
        t.qadam + 1
    FROM kategoriyalar k
    JOIN teskari_zanjir t ON k.id = t.ota_id
)
SELECT
    qadam,
    id,
    nomi,
    ota_id
FROM teskari_zanjir
ORDER BY qadam;

-- ============================================================================
-- 4-SO'ROV: REKURSIV ROLLUP ('O'ZI + BARCHA AVLODLARI' MAHSULOTLAR VA AVLODLAR SONI)
-- ============================================================================
/*
IZOH (5-talab — Qo'lda tekshiruv):
id = 2 ('Telefonlar va gadjetlar') tuguni uchun qo'lda hisob-kitob:
  - O'zining mahsulotlari (id=2):               10
  - Smartfonlar (id=4, bevosita bola):          45
  - Aqlli soatlar (id=5, bevosita bola):        20
  - Flagman smartfonlar (id=8, nevara):         30
  - Byudjet smartfonlar (id=9, nevara):         25
  Jami mahsulotlar yig'indisi = 10 + 45 + 20 + 30 + 25 = 130 ta.
  Avlodlar soni = 4 ta tugun (id: 4, 5, 8, 9).
*/
WITH RECURSIVE avlodlar AS (
    -- Har bir tugunni o'zi uchun boshlang'ich ildiz sifatida olamiz
    SELECT
        id AS ildiz_id,
        id AS joriy_id,
        mahsulot_soni
    FROM kategoriyalar

    UNION ALL

    -- Har bir tugunning barcha avlodlarini pastga qarab yig'amiz
    SELECT
        a.ildiz_id,
        k.id AS joriy_id,
        k.mahsulot_soni
    FROM kategoriyalar k
    JOIN avlodlar a ON k.ota_id = a.joriy_id
)
SELECT
    k.id,
    k.nomi,
    k.mahsulot_soni AS ozi_mahsulot,
    COUNT(a.joriy_id) - 1 AS avlodlar_soni,
    SUM(a.mahsulot_soni) AS jami_mahsulot_rollup
FROM kategoriyalar k
JOIN avlodlar a ON k.id = a.ildiz_id
GROUP BY k.id, k.nomi, k.mahsulot_soni
ORDER BY k.id;

-- ============================================================================
-- 5-BO'LIM: ATAYLAB SIKL HOSIL QILISH VA IKKI XIL SIKL HIMOYASI
-- ============================================================================
/*
IZOH (6-talab — Foreign key nega siklni bloklamaydi?):
FOREIGN KEY (ota_id REFERENCES kategoriyalar(id)) faqat murojaat qilinayotgan `ota_id` qiymati
`kategoriyalar.id` ustunida mavjudligini (referential integrity) tekshiradi. Jadvalda `id = 8`
tuguni allaqachon mavjud bo'lgani uchun `id = 1` ('Elektronika') tugunining `ota_id` ustunini
`8` ga o'zgartirish FK qoidasini buzmaydi (1 -> 8 -> 4 -> 2 -> 1 yopiq halqa hosil bo'ladi).
*/

-- Halqa hosil qilamiz: Elektronika (id=1) ning otasini o'z avlodi Flagman smartfonlar (id=8) ga ulaymiz
UPDATE kategoriyalar SET ota_id = 8 WHERE id = 1;

-- (a) 1-HIMOYA USULI: ARRAY yo'l va `NOT k.id = ANY(d.yol_idlar)`
WITH RECURSIVE himoya_array AS (
    SELECT
        id,
        nomi,
        ota_id,
        1 AS daraja,
        nomi::TEXT AS yol,
        ARRAY[id] AS yol_idlar
    FROM kategoriyalar
    WHERE id = 1

    UNION ALL

    SELECT
        k.id,
        k.nomi,
        k.ota_id,
        h.daraja + 1,
        h.yol || ' > ' || k.nomi,
        h.yol_idlar || k.id
    FROM kategoriyalar k
    JOIN himoya_array h ON k.ota_id = h.id
    WHERE NOT k.id = ANY(h.yol_idlar)
)
SELECT
    id,
    nomi,
    daraja,
    yol
FROM himoya_array
ORDER BY daraja, id;

-- (b) 2-HIMOYA USULI: PostgreSQL 14+ standart `CYCLE` bandi
WITH RECURSIVE himoya_cycle AS (
    SELECT
        id,
        nomi,
        ota_id,
        1 AS daraja,
        nomi::TEXT AS yol
    FROM kategoriyalar
    WHERE id = 1

    UNION ALL

    SELECT
        k.id,
        k.nomi,
        k.ota_id,
        h.daraja + 1,
        h.yol || ' > ' || k.nomi
    FROM kategoriyalar k
    JOIN himoya_cycle h ON k.ota_id = h.id
)
CYCLE id SET sikl_topildi TO TRUE DEFAULT FALSE USING sikl_yoli
SELECT
    id,
    nomi,
    daraja,
    yol,
    sikl_topildi
FROM himoya_cycle
ORDER BY daraja, id;

/*
IZOH (7- va 9-talablar):
1) Ikkala sikl himoyasi farqi:
   - (a) `NOT k.id = ANY(yol_idlar)` halqaga olib keluvchi qatorni WHERE shartida filtrlab,
     rekursiyani **jimgina kesadi** (takroriy tugun natijada ko'rinmaydi va halqa bo'lgani bilinmaydi).
   - (b) PostgreSQL 14+ dagi `CYCLE id SET sikl_topildi ...` bandi esa takroriy tugunga bir marta
     kirib, uni natijada chiqaradi, `sikl_topildi = TRUE` bayrog'i bilan **aniq belgilaydi** va
     shundan keyingina o'sha shox bo'ylab rekursiyani to'xtatadi.
2) Nega ilova darajasidagi tsikl N+1 muammosiga olib keladi?
   Ilova kodida har bir kategoriyaning bolalarini olish uchun alohida `SELECT * FROM kategoriyalar WHERE ota_id = ?`
   so'rovi yuborilsa, N ta tugundan iborat daraxtni to'liq aylanib chiqish uchun 1 ta ildiz so'roviga
   qo'shimcha N ta alohida tarmoq so'rovi (jami N+1 round-trip) bajariladi, `WITH RECURSIVE` esa
   barcha darajalarni bazaning o'zida bitta yaxlit so'rovda qaytaradi.
*/

-- 8-talab: Ma'lumotni dastlabki (halqasiz) holatiga qaytarish
UPDATE kategoriyalar SET ota_id = NULL WHERE id = 1;

-- Yakuniy tekshiruv: halqa bartaraf etilganini tasdiqlash
SELECT id, nomi, ota_id FROM kategoriyalar WHERE id = 1;
Barcha so'rovlar 14 ta tugun, 4 daraja chuqurlik va 2 ta ildiz (Elektronika va Kiyim-kechak) asosida yozildi, ishga tushirildi va natijalar tekshirildi.

1. Daraxt tuzilmasi va navigatsiya so'rovlari
Butun daraxt (ORDER BY yol_idlar): ARRAY[id] ustuni bo'yicha saralash har bir ota tugundan so'ng darhol uning barcha avlodlarini chiqaradi (Elektronika > Telefonlar va gadjetlar > Smartfonlar > Flagman smartfonlar), REPEAT('    ', daraja - 1) esa vizual chekinishni hosil qiladi.

Ixtiyoriy tugun shoxi: Baza qismida WHERE id = 2 (Telefonlar va gadjetlar) orqali uning ostidagi 5 ta tugundan iborat shox ajratib olinadi.

Bargdan ildizgacha teskari zanjir: Pastga va yuqoriga yurish o'rtasidagi farq faqat JOIN shartida yotadi — pastga yurishda k.ota_id = cte.id (bolalarni otaga ulash), yuqoriga yurishda esa k.id = cte.ota_id (otani bolaga ulash) ishlatiladi.

2. Rekursiv Rollup va qo'lda tekshiruv (id = 2)
ID	Kategoriya	O'z mahsuloti	Avlodlar soni	Jami Rollup
1	Elektronika	5	8	170
2	Telefonlar va gadjetlar	10	4	130
4	Smartfonlar	45	2	100
10	Kiyim-kechak	4	4	93
id = 2 (Telefonlar va gadjetlar) uchun qo'lda hisob: o'zi (10) + Smartfonlar (45) + Aqlli soatlar (20) + Flagman smartfonlar (30) + Byudjet smartfonlar (25) = 130 ta mahsulot va 4 ta avlod.

3. Sikl himoyasi va arxitektura izohlari
Nega FOREIGN KEY siklni bloklamaydi? ota_id REFERENCES kategoriyalar(id) faqat ko'rsatilgan id jadvalda mavjudligini tekshiradi. id = 8 mavjud bo'lgani sababli UPDATE kategoriyalar SET ota_id = 8 WHERE id = 1 buyrug'i cheklovni buzmaydi va 1 → 8 → 4 → 2 → 1 yopiq halqasini yaratadi.

Ikki xil himoya usuli farqi:

NOT k.id = ANY(yol_idlar): Takrorlanuvchi tugunni WHERE bandida filtrlab, halqani jimgina kesadi (siklni hosil qilgan takroriy qator natijada ko'rinmaydi).

PostgreSQL 14+ CYCLE bandi (CYCLE id SET sikl_topildi ...): Takroriy tugunga bir marta kirib, uni natijada sikl_topildi = TRUE bayrog'i bilan aniq belgilaydi va shundan so'ng o'sha shoxni to'xtatadi.

Nega ilova darajasidagi tsikl 
𝑁
+
1
N+1 ga olib keladi? Ilova kodida har bir tugunning bolalarini olish uchun alohida SELECT ... WHERE ota_id = ? so'rovi yuborilsa, 
𝑁
N ta tugunli daraxtni aylanib chiqish uchun 1 ta boshlang'ich so'rovga qo'shimcha 
𝑁
N ta tarmoq so'rovi (jami 
𝑁
+
1
N+1 round-trip) bajariladi; WITH RECURSIVE esa butun daraxtni bazaning o'zida bitta so'rovda qaytaradi.

Tozalash: Skript yakunida UPDATE kategoriyalar SET ota_id = NULL WHERE id = 1 orqali jadval dastlabki halqasiz holatiga qaytarildi.
