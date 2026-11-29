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
