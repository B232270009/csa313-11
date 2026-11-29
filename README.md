    # Лаборатори №11 — PIT мутацийн тест

**Овог, нэр** — Н. Төгөлдөр
**Оюутны код** — B232270009

```text
$ java -version
openjdk version "21.0.13.1" 2026-11-17
OpenJDK Runtime Environment (build 21.0.13.1+2-1-deb13u1-Debian)
OpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-deb13u1-Debian, mixed mode, sharing)

$ mvn -version
Apache Maven 3.9.9
Maven home: /usr/share/maven
Java version: 21.0.13.1, vendor: Debian, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.12.117+deb13-amd64", arch: "amd64", family: "unix"
```

## Алхам 1 — Эхний хоёр хэмжилт

- **JaCoCo** — Line Coverage 100% (25/25), Branch Coverage 38/41. [Maven гаралт](results/mvn-verify-start.txt) · [JaCoCo CSV](results/jacoco-start.csv)
- **PIT** — Mutation Coverage 27% (63 мутантаас 17-г илрүүлсэн). [PIT-ийн бүтэн гаралт](results/pit-start.txt)

```text
>> Generated 63 mutations Killed 17 (27%)
```

![Эхний JaCoCo тайлан. 25 мөр бүгд хамрагдсан, 41 салаанаас 3 нь хамрагдаагүй.](results/jacoco-start.png)

Line Coverage 100% гэдэг нь тестүүд кодын 25 мөрийг бүгдийг ажиллуулсныг харуулна. PIT-ийн 27% гэдэг нь тестүүд 63 өөрчлөлтөөс 17-г л илрүүлснийг харуулж байна. Жишээлбэл, `letterGrade`-ийн үр дүнг `assertNotNull`-оор шалгахад буруу үсгэн дүн буцаасан ч тест амжилттай өнгөрнө.

## Хэсэг A — Амьд мутантуудын ангилал

PIT-ийн анхны хэмжилтэд 63 мутантаас 17 нь `KILLED`, 46 нь `SURVIVED` төлөвтэй гарсан. Амьд үлдсэн 46 мутант тус бүрийн хувьд анхны кодоос ялгаатай үр дүн өгөх оролт байгаа тул бүгдийг **Тест дутуу** гэж ангилав. [PIT-ийн бүтэн гаралт](results/pit-start.txt)

Мөрийн дугаар нь [ScholarshipCalculator.java](src/main/java/mn/edu/must/sqat/ScholarshipCalculator.java) файлынх.

| Мөр | Мутаци (PIT-ийн тайлбар) | Тоо | Ангилал | Үндэслэл | Арга хэмжээ |
| --- | --- | ---: | --- | --- | --- |
| 20 | `changed conditional boundary` | 2 | Тест дутуу | `score < 0` → `score <= 0` эсвэл `score > 100` → `score >= 100` болсноор хүчинтэй 0 эсвэл 100 оноонд алдаа шиднэ. | `letterGrade(0)` → `"F"`, `letterGrade(100)` → `"A"` гэж шалгана. |
| 23, 24, 25, 26 | `changed conditional boundary` | 4 | Тест дутуу | `>=` → `>` болсноор босго дээрх 90, 80, 70, 60 оноо тус бүр нэг шат доогуур үнэлэгдэнэ. | 90, 80, 70, 60 оноонд харгалзан `"A"`, `"B"`, `"C"`, `"D"` гэж шалгана. |
| 23, 24, 25, 26 | `removed conditional - replaced comparison check with true` | 4 | Тест дутуу | Нөхцөлийг үргэлж хангагдсанаар үзэхэд 89.99, 79.99, 69.99, 59.99 оноо тус бүр нэг шат дээгүүр үнэлэгдэнэ. | Эдгээр оноонд харгалзан `"B"`, `"C"`, `"D"`, `"F"` гэж шалгана. |
| 23, 24, 25, 26 | `removed conditional - replaced comparison check with false` | 4 | Тест дутуу | Нөхцөлийг үргэлж хангагдаагүй гэж үзэхэд тухайн үсгэн дүн алгасагдаж, 95, 85, 75, 65 оноо тус бүр нэг шат доогуур үнэлэгдэнэ. | Эдгээр оноонд харгалзан `"A"`, `"B"`, `"C"`, `"D"` гэж шалгана. |
| 23, 24, 25, 26, 27 | `replaced return value with ""` | 5 | Тест дутуу | Хоосон мөр нь үсгэн дүнгээс ялгаатай ч `assertNotNull` шалгалтыг давна. | 95, 85, 75, 65, 30 онооны үсгэн дүнг `assertEquals`-оор шалгана. |
| 36 | `Changed switch default to be first case` | 1 | Тест дутуу | `"F"` дүнгийн `default` салааг `"A"` салаа руу чиглүүлснээр 40 онооны голч 0.0-оос 4.0 болж, хоёулаа одоогийн мужийн шалгалтыг давна. | `gpa(new double[]{40})` → `0.0` гэж шалгана. |
| 38, 40 | `Replaced double addition with subtraction` | 2 | Тест дутуу | `"B"` эсвэл `"D"`-ийн оноог нэмэхийн оронд хасахад `[95, 85]`-ын 3.5 эсвэл `[75, 65]`-ын 1.5 голч 0.5 болж өөрчлөгдөнө. | Хоёр массивын голчийг харгалзан 3.5, 1.5 гэж шалгана. |
| 44 | `replaced double return with 0.0d` | 1 | Тест дутуу | `[95, 85]`-ын голч 3.5-ын оронд 0.0 буцсан ч одоогийн мужийн шалгалтыг давна. | `gpa(new double[]{95, 85})` → `3.5` гэж шалгана. |
| 48 | `changed conditional boundary` | 2 | Тест дутуу | `gpa < 0` → `gpa <= 0` эсвэл `credits < 0` → `credits <= 0` болсноор голч эсвэл кредит 0 байх хүчинтэй оролтод алдаа шиднэ. | `scholarship(0, 12, false)` → `0`, `scholarship(3.0, 0, false)` → `50` гэж тус тус шалгана. |
| 48 | `removed conditional - replaced comparison check with true` | 1 | Тест дутуу | Сөрөг голчийг хориглосон шалгалт алгасагдахад `scholarship(-0.1, 12, false)` алдаа шидэхийн оронд 0 буцаана. | Сөрөг голчид `IllegalArgumentException` шидэж буйг шалгана. |
| 51 | `removed conditional - replaced equality check with true` | 1 | Тест дутуу | Зөрчилгүй оюутан ч зөрчилтэйтэй адил 0 авах тул `scholarship(4.0, 20, false)` 100-аас 0 болж өөрчлөгдөнө. | `scholarship(4.0, 20, false)` → `100` гэж шалгана. |
| 51 | `removed conditional - replaced equality check with false` | 1 | Тест дутуу | Зөрчлийн шалгалт алгасагдахад `scholarship(4.0, 20, true)` 0-ийн оронд 100 буцаана. | `scholarship(4.0, 20, true)` → `0` гэж шалгана. |
| 52 | `changed conditional boundary` | 2 | Тест дутуу | Голч 3.8 эсвэл кредит 15-ын `>=` нь `>` болоход `(3.8, 15, false)` 100-аас 70 болж өөрчлөгдөнө. | `scholarship(3.8, 15, false)` → `100` гэж шалгана. |
| 52 | `removed conditional - replaced comparison check with true` | 2 | Тест дутуу | Голч эсвэл кредитийн шалгалтын аль нэгийг алгасахад `(3.7, 15, false)` эсвэл `(3.9, 14, false)` 70-ын оронд 100 авна. | Хоёр оролт тус бүрд `70` гэж шалгана. |
| 52 | `removed conditional - replaced comparison check with false` | 2 | Тест дутуу | Голч эсвэл кредитийн нөхцөлийг үргэлж хангагдаагүй гэж үзэхэд `(3.9, 16, false)` 100-гийн оронд 70 авна. | `scholarship(3.9, 16, false)` → `100` гэж шалгана. |
| 52 | `replaced int return with 0` | 1 | Тест дутуу | Бүрэн тэтгэлгийн 100-г 0-ээр солиход одоогийн 0–100 мужийн шалгалтыг давна. | `scholarship(3.9, 16, false)` → `100` гэж шалгана. |
| 53 | `changed conditional boundary` | 2 | Тест дутуу | Голч 3.4 эсвэл кредит 12-ын `>=` нь `>` болоход `(3.4, 12, false)` 70-аас 50 болж өөрчлөгдөнө. | `scholarship(3.4, 12, false)` → `70` гэж шалгана. |
| 53 | `removed conditional - replaced comparison check with true` | 2 | Тест дутуу | Голч эсвэл кредитийн шалгалтын аль нэгийг алгасахад `(3.3, 12, false)` эсвэл `(3.5, 11, false)` 50-ын оронд 70 авна. | Хоёр оролт тус бүрд `50` гэж шалгана. |
| 53 | `removed conditional - replaced comparison check with false` | 2 | Тест дутуу | Голч эсвэл кредитийн нөхцөлийг үргэлж хангагдаагүй гэж үзэхэд `(3.5, 13, false)` 70-ын оронд 50 авна. | `scholarship(3.5, 13, false)` → `70` гэж шалгана. |
| 53 | `replaced int return with 0` | 1 | Тест дутуу | 70-ыг 0-ээр солиход одоогийн 0–100 мужийн шалгалтыг давна. | `scholarship(3.5, 13, false)` → `70` гэж шалгана. |
| 54 | `changed conditional boundary` | 1 | Тест дутуу | `gpa >= 3.0` → `gpa > 3.0` болоход яг 3.0 голчтой оюутны тэтгэлэг 50-аас 0 болж өөрчлөгдөнө. | `scholarship(3.0, 5, false)` → `50` гэж шалгана. |
| 54 | `removed conditional - replaced comparison check with true` | 1 | Тест дутуу | Голчийн шалгалт алгасагдахад `(2.9, 5, false)` 0-ийн оронд 50 авна. | `scholarship(2.9, 5, false)` → `0` гэж шалгана. |
| 54 | `removed conditional - replaced comparison check with false` | 1 | Тест дутуу | Голчийн нөхцөлийг үргэлж хангагдаагүй гэж үзэхэд `(3.1, 5, false)` 50-ын оронд 0 авна. | `scholarship(3.1, 5, false)` → `50` гэж шалгана. |
| 54 | `replaced int return with 0` | 1 | Тест дутуу | 50-ыг 0-ээр солиход одоогийн 0–100 мужийн шалгалтыг давна. | `scholarship(3.1, 5, false)` → `50` гэж шалгана. |

## Хэсэг B — Тестүүдийг сайжруулсан нь

| Хэмжилт | Илрүүлсэн мутант | Mutation Coverage | PIT-ийн бүтэн гаралт |
| --- | ---: | ---: | --- |
| Эхлэл | 17/63 | 27% | [pit-start.txt](results/pit-start.txt) |
| B1 — Яг утгын assertion | 45/63 | 71% | [pit-B1.txt](results/pit-B1.txt) |
| B2 — Зааг утгын тест | 63/63 | 100% | [pit-B2.txt](results/pit-B2.txt) |

B1-д эхний тестүүдийн оролтыг хэвээр авч, үсгэн дүн, голч болон тэтгэлгийн хувийг `assertEquals`-оор шалгахад 28 мутант нэмж илрэв. B2-д оноо, голч, кредитийн зааг ба оролтын хязгаарыг шалгаж, үсгэн дүн бүрийн голчийн оноог тусад нь баталгаажуулахад үлдсэн 18 мутант илрэв.

![B2-ийн PIT тайлан. Mutation Coverage ба Test Strength тус бүр 100% (63/63).](results/pit-B2.png)

## Хэсэг C — Гараар хийсэн мутаци

`scholarship()`-ийн `gpa >= 3.8` нөхцөлийг `gpa > 3.8` болгож түр өөрчлөөд `mvn test` ажиллуулав. 31 тестээс `scholarship_returnsExpectedPercentAtBoundaries(double, int, int)[1]` ганцаараа унасан. Голч 3.8, кредит 15, сахилгын зөрчилгүй үед 100 хувийн тэтгэлэг өгөх ёстой ч мутант эхний босгыг алгасаж 70 буцаав. [Maven-ийн бүтэн гаралт](results/mvn-test-manual-mutant.txt)

```text
[ERROR]   ScholarshipCalculatorTest.scholarship_returnsExpectedPercentAtBoundaries:82 expected: <100> but was: <70>
```

Эх кодыг буцааж сэргээсний дараа `mvn test`-ээр 31 тест бүгд тэнцэв.

### Equivalent мутантын жишээ

`if (hasViolation) return 0;` мөрийг `if (hasViolation) return credits - credits;` гэж сольсон ч бүх `int` утгын хувьд өөрөөс нь өөрийг нь хасахад 0 гарна. Нөхцөл болон оролтын шалгалт хэвээр учраас ижил оролт бүрд буцах утга, шидэх алдаа ижил байна.

## Дүгнэлт

JaCoCo-ийн мөрийн хамралт нь тест ажиллах үед кодын хэдэн мөр гүйцэтгэгдсэнийг харуулдаг. PIT-ийн mutation score нь кодод зориуд хийсэн өөрчлөлтүүдийн хэдийг тестийн багц илрүүлснийг хэмждэг. Эхний тестүүд 25 мөрийг бүгдийг гүйцэтгэсэн ч 63 мутантаас 17-г (27%) илрүүлсэн нь буцах утгыг илүү нарийн шалгах хэрэгтэйг харуулсан. B1-д хүлээгдэж буй утгыг `assertEquals`-оор шалгахад 45 мутант (71%) илэрсэн. B2-д зааг утгын тест нэмэхэд 63 мутант бүгд (100%) илэрсэн бөгөөд гар мутацийн туршилтаар яг 3.8 голчтой оюутанд 100-ын оронд 70 буцаах алдааг шинэ тест барьсан. AI-аар бичүүлсэн тестүүд өндөр хамралттай байсан ч сул assertion эсвэл орхигдсон зааг утгаас болж алдааг өнгөрөөж болно. Тиймээс AI-аар үүсгэсэн тестийг PIT-ээр ажиллуулж, амьд үлдсэн мутант бүрийн зан төлөвийг шаардлагатай тулган, дутуу assertion эсвэл оролтын утгыг нэмж шалгана.
