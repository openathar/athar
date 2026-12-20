# Fachprüfung der Du'as und Hadith-Texte

Erzeugt mit `mobile/scripts/duas/review-pack.ts` aus dem Datenstand der App. 42 Du'as, 1 Überlieferung, 13 Propheten, 9 Gebets-Sunnah-Hinweise, 7 Kalendertage.

**Status: nicht geprüft.** Die Bedeutungen und Anlässe sind für Athar geschrieben (keine Übersetzung kopiert) und die App kennzeichnet sie bis zur Freigabe als Entwurf (`MEANINGS_APPROVED = false` in `data/adhkar.ts` und `data/narrations.ts`, `TRANSLATIONS_APPROVED` bei den Namen).

## 1. Was geprüft wird, und was nicht

| Geprüft werden | Nicht Teil dieses Pakets |
|---|---|
| Der arabische Text jedes Du'as gegen die genannte Quelle (Wortlaut, Vokalisierung) | Koranverse: unverändert aus Tanzil (Arabisch) und QuranEnc (Übersetzung), nicht von uns formuliert |
| Die Einstufung (sahih/hasan) und die Hadith-Nummer | pl, tr, ru, bs, ur: Entwürfe für muttersprachliche Korrektur, nicht für die Fachprüfung |
| Bedeutung (en, de): gibt sie den arabischen Text richtig wieder, ohne etwas hinzuzufügen? | Namen Allahs (eigene Datei `divine-names.ts`, eigene Freigabe) |
| Anlass und Anzahl: sagt das Hadith das so? | Rechtliche Wertung (Fatwa): die App nennt Quellen, sie urteilt nicht |
| Zuordnung zu Tageszeiten, Adhkar-Listen und Hijri-Tagen | |

**Wie die Texte entstanden sind:** Der arabische Text wird mit `scripts/duas/` wörtlich aus dem offenen Datensatz `fawazahmed0/hadith-api` (Unlicense) geschnitten, nichts aus dem Gedächtnis. Aufgenommen sind nur Überlieferungen, die in Bukhari/Muslim stehen oder von al-Albani als sahih/hasan eingestuft sind. Ein reines Urteil über die Überlieferungskette ("Hasan Isnad") reicht nicht (Abu Dawud 5090 ist deshalb draußen). Die Nummern folgen sunnah.com; in manchen gedruckten Ausgaben weichen sie ab (Muslim 2655 dort 2654).

Einstufungen im Bestand: Sahih 38, Hasan 4.

**Bitte besonders prüfen (Entscheidungen, die ich getroffen habe):**

1. Ein Einwand eines anderen Gelehrten (Zubair Ali Zai: da'if) neben al-Albanis sahih/hasan nimmt ein Du'a **nicht** aus dem Bestand. Betrifft Tirmidhi 2140, 3451, 3513, 3585, Ibn Majah 925 und Abu Dawud 5094. Ist das für eine Anwendung ohne Warnhinweis vertretbar?
2. Bukhari 834 hat im Datensatz beschädigte Zeichen; `zalamtu` ist deshalb aus Bukhari 6326 geschnitten (gleicher Wortlaut).
3. Bei mehreren Fassungen wurde die ohne Einschub des Überlieferers gewählt (Muslim 2723 in der Fassung von Za'idah; Ibn Majah 3871 statt Abu Dawud 5074).
4. Muslim 2723 steht nur am Abend: die Morgenform wird im Hadith nur beschrieben ("am Morgen sagte er dasselbe"), nicht wörtlich zitiert.
5. Bewusst nicht aufgenommen: Ayat al-Kursi als Morgen-/Abend-Dhikr (die Überlieferung steht nicht in den fünf Sammlungen des Datensatzes) und alle von al-Albani als da'if/mawdu' eingestuften Texte (Abu Dawud 5069, 5072, 5073, 5081, 5084). Fehlt aus Ihrer Sicht etwas Wichtiges, das die Kriterien erfüllt?

Jeder Eintrag unten hat einen Entscheidungskasten: ☐ in Ordnung · ☐ ändern: ______. Der Quelllink öffnet die Stelle auf sunnah.com zum Vergleich (Linkformat `sunnah.com/<Sammlung>:<Nummer>`, beim Erzeugen nicht einzeln geöffnet).

## 2. Du'as aus den Hadith-Sammlungen

### 2.1 `wake` — On waking up

> الْحَمْدُ لِلَّهِ الَّذِي أَحْيَانَا بَعْدَ مَا أَمَاتَنَا وَإِلَيْهِ النُّشُورُ

- **Quelle:** Sahih al-Bukhari 6312 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6312)
- **Anlass (en):** On waking up
- **Anlass (de):** Beim Aufwachen
- **Anlass (ar):** عند الاستيقاظ
- **Bedeutung (en):** All praise is for Allah, who gave us life after He had caused us to die, and to Him is the rising.
- **Bedeutung (de):** Alles Lob gebührt Allah, der uns wieder belebt hat, nachdem Er uns sterben ließ, und zu Ihm ist die Auferstehung.
- **Gezeigt in:** Tageszeit fajr; Du'as durch den Tag: wake
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.2 `afterFajr` — After the Fajr prayer

> اللَّهُمَّ إِنِّي أَسْأَلُكَ عِلْمًا نَافِعًا، وَرِزْقًا طَيِّبًا، وَعَمَلاً مُتَقَبَّلاً

- **Quelle:** Sunan Ibn Majah 925 · Einstufung: Sahih · [vergleichen](https://sunnah.com/ibnmajah:925)
- **Anlass (en):** After the Fajr prayer
- **Anlass (de):** Nach dem Fadschr-Gebet
- **Anlass (ar):** بعد السلام من صلاة الصبح
- **Bedeutung (en):** O Allah, I ask You for knowledge that benefits, provision that is good, and deeds that are accepted.
- **Bedeutung (de):** O Allah, ich bitte Dich um nützliches Wissen, gute Versorgung und Taten, die angenommen werden.
- **Gezeigt in:** Tageszeit fajr; Adhkar Morgen; Du'as durch den Tag: morning
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.3 `morning` — In the morning

> اللَّهُمَّ بِكَ أَصْبَحْنَا وَبِكَ أَمْسَيْنَا وَبِكَ نَحْيَا وَبِكَ نَمُوتُ وَإِلَيْكَ الْمَصِيرُ

- **Quelle:** Jami` at-Tirmidhi 3391 · Einstufung: Sahih · [vergleichen](https://sunnah.com/tirmidhi:3391)
- **Anlass (en):** In the morning
- **Anlass (de):** Am Morgen
- **Anlass (ar):** في الصباح
- **Bedeutung (en):** O Allah, by You we reach the morning and by You the evening, by You we live and by You we die, and to You is the return.
- **Bedeutung (de):** O Allah, durch Dich erreichen wir den Morgen und durch Dich den Abend, durch Dich leben wir und durch Dich sterben wir, und zu Dir ist die Heimkehr.
- **Gezeigt in:** Tageszeit fajr; Adhkar Morgen; Du'as durch den Tag: morning
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.4 `subhan100` — Morning and evening, a hundred times

> سُبْحَانَ اللَّهِ وَبِحَمْدِهِ

- **Quelle:** Sahih Muslim 2692 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2692)
- **Anzahl laut Hadith:** 100×
- **Anlass (en):** Morning and evening, a hundred times
- **Anlass (de):** Morgens und abends, hundertmal
- **Anlass (ar):** حين يصبح وحين يمسي، مائة مرة
- **Bedeutung (en):** Glory be to Allah, and praise be to Him.
- **Bedeutung (de):** Gepriesen sei Allah, und Lob sei Ihm.
- **Gezeigt in:** Tageszeit fajr; Tageszeit asr; Adhkar Morgen; Adhkar Abend
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.5 `aslih` — He ﷺ used to say it

> اللَّهُمَّ أَصْلِحْ لِي دِينِيَ الَّذِي هُوَ عِصْمَةُ أَمْرِي وَأَصْلِحْ لِي دُنْيَاىَ الَّتِي فِيهَا مَعَاشِي وَأَصْلِحْ لِي آخِرَتِي الَّتِي فِيهَا مَعَادِي وَاجْعَلِ الْحَيَاةَ زِيَادَةً لِي فِي كُلِّ خَيْرٍ وَاجْعَلِ الْمَوْتَ رَاحَةً لِي مِنْ كُلِّ شَرٍّ

- **Quelle:** Sahih Muslim 2720 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2720)
- **Anlass (en):** He ﷺ used to say it
- **Anlass (de):** Er ﷺ pflegte es zu sagen
- **Anlass (ar):** كان رسول الله ﷺ يقوله
- **Bedeutung (en):** O Allah, set right for me my religion, which is the safeguard of my affairs; set right for me my world, in which is my living; set right for me my Hereafter, to which is my return; make life an increase for me in every good, and make death a rest for me from every evil.
- **Bedeutung (de):** O Allah, bringe mir meine Religion in Ordnung, die der Schutz meiner Angelegenheiten ist; bringe mir meine Welt in Ordnung, in der mein Lebensunterhalt liegt; bringe mir mein Jenseits in Ordnung, zu dem meine Rückkehr ist; mache das Leben für mich zu einer Mehrung in allem Guten und den Tod zu einer Ruhe vor allem Übel.
- **Gezeigt in:** Tageszeit fajr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.6 `nafsi` — He ﷺ used to say it

> اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنَ الْعَجْزِ وَالْكَسَلِ وَالْجُبْنِ وَالْبُخْلِ وَالْهَرَمِ وَعَذَابِ الْقَبْرِ اللَّهُمَّ آتِ نَفْسِي تَقْوَاهَا وَزَكِّهَا أَنْتَ خَيْرُ مَنْ زَكَّاهَا أَنْتَ وَلِيُّهَا وَمَوْلاَهَا اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنْ عِلْمٍ لاَ يَنْفَعُ وَمِنْ قَلْبٍ لاَ يَخْشَعُ وَمِنْ نَفْسٍ لاَ تَشْبَعُ وَمِنْ دَعْوَةٍ لاَ يُسْتَجَابُ لَهَا

- **Quelle:** Sahih Muslim 2722 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2722)
- **Anlass (en):** He ﷺ used to say it
- **Anlass (de):** Er ﷺ pflegte es zu sagen
- **Anlass (ar):** كان رسول الله ﷺ يقوله
- **Bedeutung (en):** O Allah, I seek refuge in You from helplessness and laziness, from cowardice and miserliness, from decrepit old age and the punishment of the grave. O Allah, give my soul its piety and purify it — You are the best to purify it; You are its Protector and its Master. O Allah, I seek refuge in You from knowledge that does not benefit, from a heart that is not humble, from a soul that is never satisfied, and from a du’a that is not answered.
- **Bedeutung (de):** O Allah, ich suche Zuflucht bei Dir vor Unvermögen und Trägheit, vor Feigheit und Geiz, vor Altersschwäche und der Strafe des Grabes. O Allah, gib meiner Seele ihre Gottesfurcht und läutere sie — Du bist der Beste, der sie läutert; Du bist ihr Beschützer und ihr Herr. O Allah, ich suche Zuflucht bei Dir vor Wissen, das nicht nützt, vor einem Herzen, das nicht demütig ist, vor einer Seele, die nicht satt wird, und vor einem Du’a, das nicht erhört wird.
- **Gezeigt in:** Tageszeit fajr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.7 `bismillah` — Morning and evening, three times

> بِسْمِ اللَّهِ الَّذِي لاَ يَضُرُّ مَعَ اسْمِهِ شَىْءٌ فِي الأَرْضِ وَلاَ فِي السَّمَاءِ وَهُوَ السَّمِيعُ الْعَلِيمُ

- **Quelle:** Sunan Abi Dawud 5088 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:5088)
- **Anzahl laut Hadith:** 3×
- **Anlass (en):** Morning and evening, three times
- **Anlass (de):** Morgens und abends, dreimal
- **Anlass (ar):** صباحًا ومساءً، ثلاث مرات
- **Bedeutung (en):** In the name of Allah, with whose name nothing on earth or in the heavens can cause harm, and He is the All-Hearing, the All-Knowing.
- **Bedeutung (de):** Im Namen Allahs, mit dessen Namen nichts auf der Erde und nichts im Himmel schaden kann; und Er ist der Allhörende, der Allwissende.
- **Gezeigt in:** Tageszeit sunrise; Tageszeit maghrib; Adhkar Morgen; Adhkar Abend; Du'as durch den Tag: morning
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.8 `tahlil100` — A hundred times in a day

> لاَ إِلَهَ إِلاَّ اللَّهُ، وَحْدَهُ لاَ شَرِيكَ لَهُ، لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ، وَهْوَ عَلَى كُلِّ شَىْءٍ قَدِيرٌ

- **Quelle:** Sahih al-Bukhari 6403 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6403)
- **Anzahl laut Hadith:** 100×
- **Anlass (en):** A hundred times in a day
- **Anlass (de):** Hundertmal am Tag
- **Anlass (ar):** في يوم مائة مرة
- **Bedeutung (en):** There is no god but Allah alone, without partner. His is the dominion and His the praise, and He has power over all things.
- **Bedeutung (de):** Es gibt keinen Gott außer Allah allein, ohne Teilhaber. Ihm gehört die Herrschaft und Ihm das Lob, und Er hat Macht über alle Dinge.
- **Gezeigt in:** Tageszeit sunrise; Adhkar Morgen
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.9 `worry` — He ﷺ said it often

> اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنَ الْهَمِّ وَالْحَزَنِ وَالْعَجْزِ وَالْكَسَلِ وَالْبُخْلِ وَالْجُبْنِ وَضَلَعِ الدَّيْنِ وَغَلَبَةِ الرِّجَالِ

- **Quelle:** Sahih al-Bukhari 2893 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:2893)
- **Anlass (en):** He ﷺ said it often
- **Anlass (de):** Er ﷺ sagte es oft
- **Anlass (ar):** كان ﷺ يكثر من قوله
- **Bedeutung (en):** O Allah, I seek refuge in You from worry and grief, from helplessness and laziness, from miserliness and cowardice, from the burden of debt and from being overpowered by people.
- **Bedeutung (de):** O Allah, ich suche Zuflucht bei Dir vor Sorge und Kummer, vor Unvermögen und Trägheit, vor Geiz und Feigheit, vor der Last der Schulden und davor, von Menschen überwältigt zu werden.
- **Gezeigt in:** Tageszeit sunrise
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.10 `hasana` — His ﷺ most frequent du’a

> رَبَّنَا آتِنَا فِي الدُّنْيَا حَسَنَةً، وَفِي الآخِرَةِ حَسَنَةً، وَقِنَا عَذَابَ النَّارِ

- **Quelle:** Sahih al-Bukhari 6389 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6389)
- **Anlass (en):** His ﷺ most frequent du’a
- **Anlass (de):** Sein ﷺ häufigstes Du’a
- **Anlass (ar):** أكثر دعاء النبي ﷺ
- **Bedeutung (en):** Our Lord, give us good in this world and good in the Hereafter, and protect us from the punishment of the Fire.
- **Bedeutung (de):** Unser Herr, gib uns im Diesseits Gutes und im Jenseits Gutes und bewahre uns vor der Strafe des Feuers.
- **Gezeigt in:** Tageszeit sunrise; Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.11 `ilm` — He ﷺ used to say it

> اللَّهُمَّ انْفَعْنِي بِمَا عَلَّمْتَنِي وَعَلِّمْنِي مَا يَنْفَعُنِي وَزِدْنِي عِلْمًا

- **Quelle:** Sunan Ibn Majah 251 · Einstufung: Sahih · [vergleichen](https://sunnah.com/ibnmajah:251)
- **Anlass (en):** He ﷺ used to say it
- **Anlass (de):** Er ﷺ pflegte es zu sagen
- **Anlass (ar):** كان رسول الله ﷺ يقوله
- **Bedeutung (en):** O Allah, benefit me with what You have taught me, teach me what will benefit me, and increase me in knowledge.
- **Bedeutung (de):** O Allah, lass mich Nutzen ziehen aus dem, was Du mich gelehrt hast, lehre mich, was mir nützt, und mehre mein Wissen.
- **Gezeigt in:** Tageszeit sunrise
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.12 `ikfini` — For a debt — Ali passed it on from him ﷺ: even a debt as big as a mountain, Allah would settle it

> اللَّهُمَّ اكْفِنِي بِحَلاَلِكَ عَنْ حَرَامِكَ وَأَغْنِنِي بِفَضْلِكَ عَمَّنْ سِوَاكَ

- **Quelle:** Jami` at-Tirmidhi 3563 · Einstufung: Hasan · [vergleichen](https://sunnah.com/tirmidhi:3563)
- **Anlass (en):** For a debt — Ali passed it on from him ﷺ: even a debt as big as a mountain, Allah would settle it
- **Anlass (de):** Bei Schulden — Ali gab es von ihm ﷺ weiter: selbst eine Schuld so groß wie ein Berg würde Allah begleichen
- **Anlass (ar):** لقضاء الدَّين — علّمه عليٌّ عن النبي ﷺ: لو كان عليك مثل جبل دَينًا أدّاه الله عنك
- **Bedeutung (en):** O Allah, suffice me with what You have made lawful instead of what You have forbidden, and by Your grace make me free of need of all besides You.
- **Bedeutung (de):** O Allah, lass mir das von Dir Erlaubte genügen statt des Verbotenen, und mache mich durch Deine Huld unabhängig von allen außer Dir.
- **Gezeigt in:** Tageszeit sunrise
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.13 `dhikr` — At the end of every prayer

> اللَّهُمَّ أَعِنِّي عَلَى ذِكْرِكَ وَشُكْرِكَ وَحُسْنِ عِبَادَتِكَ

- **Quelle:** Sunan Abi Dawud 1522 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:1522)
- **Anlass (en):** At the end of every prayer
- **Anlass (de):** Am Ende jedes Gebets
- **Anlass (ar):** في دبر كل صلاة
- **Bedeutung (en):** O Allah, help me to remember You, to thank You, and to worship You well.
- **Bedeutung (de):** O Allah, hilf mir, Deiner zu gedenken, Dir zu danken und Dir auf schöne Weise zu dienen.
- **Gezeigt in:** Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.14 `heart` — He ﷺ said it often

> يَا مُقَلِّبَ الْقُلُوبِ ثَبِّتْ قَلْبِي عَلَى دِينِكَ

- **Quelle:** Jami` at-Tirmidhi 2140 · Einstufung: Sahih · [vergleichen](https://sunnah.com/tirmidhi:2140)
- **Anlass (en):** He ﷺ said it often
- **Anlass (de):** Er ﷺ sagte es oft
- **Anlass (ar):** كان ﷺ يكثر أن يقوله
- **Bedeutung (en):** O Turner of hearts, keep my heart firm upon Your religion.
- **Bedeutung (de):** O Du, der die Herzen wendet, festige mein Herz in Deiner Religion.
- **Gezeigt in:** Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.15 `huda` — One of his ﷺ du’as

> اللَّهُمَّ إِنِّي أَسْأَلُكَ الْهُدَى وَالتُّقَى وَالْعَفَافَ وَالْغِنَى

- **Quelle:** Sahih Muslim 2721 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2721)
- **Anlass (en):** One of his ﷺ du’as
- **Anlass (de):** Eines seiner ﷺ Bittgebete
- **Anlass (ar):** من دعاء النبي ﷺ
- **Bedeutung (en):** O Allah, I ask You for guidance, piety, chastity and freedom from need.
- **Bedeutung (de):** O Allah, ich bitte Dich um Rechtleitung, Gottesfurcht, Keuschheit und Unabhängigkeit.
- **Gezeigt in:** Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.16 `zalamtu` — In the prayer — he ﷺ taught it to Abu Bakr

> اللَّهُمَّ إِنِّي ظَلَمْتُ نَفْسِي ظُلْمًا كَثِيرًا، وَلاَ يَغْفِرُ الذُّنُوبَ إِلاَّ أَنْتَ، فَاغْفِرْ لِي مَغْفِرَةً مِنْ عِنْدِكَ، وَارْحَمْنِي، إِنَّكَ أَنْتَ الْغَفُورُ الرَّحِيمُ

- **Quelle:** Sahih al-Bukhari 6326 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6326)
- **Anlass (en):** In the prayer — he ﷺ taught it to Abu Bakr
- **Anlass (de):** Im Gebet — er ﷺ lehrte es Abu Bakr
- **Anlass (ar):** في الصلاة — علّمه النبي ﷺ أبا بكر
- **Bedeutung (en):** O Allah, I have wronged myself greatly, and none forgives sins but You; so forgive me with forgiveness from You and have mercy on me — You are the Forgiving, the Merciful.
- **Bedeutung (de):** O Allah, ich habe mir selbst viel Unrecht getan, und niemand vergibt die Sünden außer Dir; so vergib mir mit Vergebung von Dir und erbarme Dich meiner — Du bist der Allvergebende, der Barmherzige.
- **Gezeigt in:** Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.17 `sarrif` — He ﷺ said it after telling that the hearts are between two fingers of the Most Merciful

> اللَّهُمَّ مُصَرِّفَ الْقُلُوبِ صَرِّفْ قُلُوبَنَا عَلَى طَاعَتِكَ

- **Quelle:** Sahih Muslim 2655 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2655)
- **Anlass (en):** He ﷺ said it after telling that the hearts are between two fingers of the Most Merciful
- **Anlass (de):** Er ﷺ sagte es, nachdem er sagte, dass die Herzen zwischen zwei Fingern des Allerbarmers sind
- **Anlass (ar):** قاله ﷺ بعد أن أخبر أن القلوب بين إصبعين من أصابع الرحمن
- **Bedeutung (en):** O Allah, Turner of hearts, turn our hearts to obeying You.
- **Bedeutung (de):** O Allah, Du Wender der Herzen, wende unsere Herzen zum Gehorsam Dir gegenüber.
- **Gezeigt in:** Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.18 `sadad` — He ﷺ taught it to Ali

> اللَّهُمَّ اهْدِنِي وَسَدِّدْنِي

- **Quelle:** Sahih Muslim 2725 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2725)
- **Anlass (en):** He ﷺ taught it to Ali
- **Anlass (de):** Er ﷺ lehrte es Ali
- **Anlass (ar):** علّمه النبي ﷺ عليًّا
- **Bedeutung (en):** O Allah, guide me and keep me on the right course.
- **Bedeutung (de):** O Allah, leite mich recht und lass mich das Richtige treffen.
- **Gezeigt in:** Tageszeit dhuhr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.19 `evening` — In the evening

> أَمْسَيْنَا وَأَمْسَى الْمُلْكُ لِلَّهِ وَالْحَمْدُ لِلَّهِ لاَ إِلَهَ إِلاَّ اللَّهُ وَحْدَهُ لاَ شَرِيكَ لَهُ

- **Quelle:** Sahih Muslim 2723 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2723)
- **Anlass (en):** In the evening
- **Anlass (de):** Am Abend
- **Anlass (ar):** في المساء
- **Bedeutung (en):** We have reached the evening and the dominion belongs to Allah. Praise is for Allah. There is no god but Allah alone, without partner.
- **Bedeutung (de):** Wir haben den Abend erreicht, und die Herrschaft gehört Allah. Das Lob gebührt Allah. Es gibt keinen Gott außer Allah allein, ohne Teilhaber.
- **Gezeigt in:** Tageszeit asr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.20 `eveningBi` — In the evening

> اللَّهُمَّ بِكَ أَمْسَيْنَا وَبِكَ أَصْبَحْنَا وَبِكَ نَحْيَا وَبِكَ نَمُوتُ وَإِلَيْكَ النُّشُورُ

- **Quelle:** Jami` at-Tirmidhi 3391 · Einstufung: Sahih · [vergleichen](https://sunnah.com/tirmidhi:3391)
- **Anlass (en):** In the evening
- **Anlass (de):** Am Abend
- **Anlass (ar):** في المساء
- **Bedeutung (en):** O Allah, by You we reach the evening and by You the morning, by You we live and by You we die, and to You is the rising.
- **Bedeutung (de):** O Allah, durch Dich erreichen wir den Abend und durch Dich den Morgen, durch Dich leben wir und durch Dich sterben wir, und zu Dir ist die Auferstehung.
- **Gezeigt in:** Tageszeit asr; Adhkar Abend; Du'as durch den Tag: evening
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.21 `sayyid` — Morning and evening — the master of seeking forgiveness

> اللَّهُمَّ أَنْتَ رَبِّي، لاَ إِلَهَ إِلاَّ أَنْتَ، خَلَقْتَنِي وَأَنَا عَبْدُكَ، وَأَنَا عَلَى عَهْدِكَ وَوَعْدِكَ مَا اسْتَطَعْتُ، أَعُوذُ بِكَ مِنْ شَرِّ مَا صَنَعْتُ، أَبُوءُ لَكَ بِنِعْمَتِكَ عَلَىَّ وَأَبُوءُ لَكَ بِذَنْبِي، فَاغْفِرْ لِي، فَإِنَّهُ لاَ يَغْفِرُ الذُّنُوبَ إِلاَّ أَنْتَ

- **Quelle:** Sahih al-Bukhari 6306 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6306)
- **Anlass (en):** Morning and evening — the master of seeking forgiveness
- **Anlass (de):** Morgens und abends — das Beste der Vergebungsbitten
- **Anlass (ar):** صباحًا ومساءً — سيد الاستغفار
- **Bedeutung (en):** O Allah, You are my Lord; there is no god but You. You created me and I am Your servant, and I keep to Your covenant and promise as far as I am able. I seek refuge in You from the evil of what I have done. I acknowledge Your favour upon me and I acknowledge my sin, so forgive me, for none forgives sins but You.
- **Bedeutung (de):** O Allah, Du bist mein Herr, es gibt keinen Gott außer Dir. Du hast mich erschaffen, und ich bin Dein Diener. Ich halte an Deinem Bund und Versprechen fest, so gut ich kann. Ich suche Zuflucht bei Dir vor dem Übel dessen, was ich getan habe. Ich bekenne Deine Gnade an mir und bekenne meine Sünde. So vergib mir, denn niemand vergibt die Sünden außer Dir.
- **Gezeigt in:** Tageszeit asr; Tageszeit isha; Adhkar Morgen; Adhkar Abend
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.22 `zawal` — One of his ﷺ du’as

> اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنْ زَوَالِ نِعْمَتِكَ وَتَحَوُّلِ عَافِيَتِكَ وَفُجَاءَةِ نِقْمَتِكَ وَجَمِيعِ سَخَطِكَ

- **Quelle:** Sahih Muslim 2739 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2739)
- **Anlass (en):** One of his ﷺ du’as
- **Anlass (de):** Eines seiner ﷺ Du’as
- **Anlass (ar):** من دعاء رسول الله ﷺ
- **Bedeutung (en):** O Allah, I seek refuge in You from the passing of Your blessing, from the turning of the well-being You gave, from the suddenness of Your punishment, and from all Your displeasure.
- **Bedeutung (de):** O Allah, ich suche Zuflucht bei Dir davor, dass Deine Gnade schwindet und das Wohlergehen von Dir sich wendet, vor Deiner plötzlichen Strafe und vor all Deinem Zorn.
- **Gezeigt in:** Tageszeit asr
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.23 `words` — In the evening, and when stopping at a place

> أَعُوذُ بِكَلِمَاتِ اللَّهِ التَّامَّاتِ مِنْ شَرِّ مَا خَلَقَ

- **Quelle:** Sahih Muslim 2709 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2709)
- **Anlass (en):** In the evening, and when stopping at a place
- **Anlass (de):** Am Abend und wenn man irgendwo Halt macht
- **Anlass (ar):** في المساء وإذا نزل منزلًا
- **Bedeutung (en):** I seek refuge in the perfect words of Allah from the evil of what He has created.
- **Bedeutung (de):** Ich suche Zuflucht bei den vollkommenen Worten Allahs vor dem Übel dessen, was Er erschaffen hat.
- **Gezeigt in:** Tageszeit maghrib; Adhkar Abend; Du'as durch den Tag: evening
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.24 `afiyaDA` — Morning and evening — he ﷺ never left it

> اللَّهُمَّ إِنِّي أَسْأَلُكَ الْعَافِيَةَ فِي الدُّنْيَا وَالآخِرَةِ

- **Quelle:** Sunan Abi Dawud 5074 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:5074)
- **Anlass (en):** Morning and evening — he ﷺ never left it
- **Anlass (de):** Morgens und abends — er ﷺ ließ es nie aus
- **Anlass (ar):** صباحًا ومساءً — لم يكن ﷺ يدعه
- **Bedeutung (en):** O Allah, I ask You for well-being in this world and the Hereafter.
- **Bedeutung (de):** O Allah, ich bitte Dich um Wohlergehen im Diesseits und im Jenseits.
- **Gezeigt in:** Tageszeit maghrib
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.25 `karb` — In distress

> لاَ إِلَهَ إِلاَّ اللَّهُ الْعَظِيمُ الْحَلِيمُ، لاَ إِلَهَ إِلاَّ اللَّهُ رَبُّ الْعَرْشِ الْعَظِيمِ، لاَ إِلَهَ إِلاَّ اللَّهُ رَبُّ السَّمَوَاتِ، وَرَبُّ الأَرْضِ، وَرَبُّ الْعَرْشِ الْكَرِيمِ

- **Quelle:** Sahih al-Bukhari 6346 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6346)
- **Anlass (en):** In distress
- **Anlass (de):** In Bedrängnis
- **Anlass (ar):** عند الكرب
- **Bedeutung (en):** There is no god but Allah, the Mighty, the Forbearing. There is no god but Allah, Lord of the mighty Throne. There is no god but Allah, Lord of the heavens, Lord of the earth and Lord of the noble Throne.
- **Bedeutung (de):** Es gibt keinen Gott außer Allah, dem Gewaltigen, dem Nachsichtigen. Es gibt keinen Gott außer Allah, dem Herrn des gewaltigen Thrones. Es gibt keinen Gott außer Allah, dem Herrn der Himmel, dem Herrn der Erde und dem Herrn des edlen Thrones.
- **Gezeigt in:** Tageszeit maghrib
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.26 `hayy` — When something distressed him ﷺ

> يَا حَىُّ يَا قَيُّومُ بِرَحْمَتِكَ أَسْتَغِيثُ

- **Quelle:** Jami` at-Tirmidhi 3524 · Einstufung: Hasan · [vergleichen](https://sunnah.com/tirmidhi:3524)
- **Anlass (en):** When something distressed him ﷺ
- **Anlass (de):** Wenn ihn ﷺ etwas bedrückte
- **Anlass (ar):** كان ﷺ إذا كربه أمر قال
- **Bedeutung (en):** O Ever-Living, O Sustainer of all, by Your mercy I seek help.
- **Bedeutung (de):** O Lebendiger, o Beständiger, bei Deiner Barmherzigkeit suche ich Hilfe.
- **Gezeigt in:** Tageszeit maghrib
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.27 `sleep` — Before sleeping

> بِاسْمِكَ أَمُوتُ وَأَحْيَا

- **Quelle:** Sahih al-Bukhari 6312 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6312)
- **Anlass (en):** Before sleeping
- **Anlass (de):** Vor dem Schlafen
- **Anlass (ar):** عند النوم
- **Bedeutung (en):** In Your name I die and I live.
- **Bedeutung (de):** In Deinem Namen sterbe ich und lebe ich.
- **Gezeigt in:** Tageszeit isha; Du'as durch den Tag: sleep
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.28 `bismikaRabb` — Lying down to sleep, after shaking out the bed

> بِاسْمِكَ رَبِّ وَضَعْتُ جَنْبِي، وَبِكَ أَرْفَعُهُ، إِنْ أَمْسَكْتَ نَفْسِي فَارْحَمْهَا، وَإِنْ أَرْسَلْتَهَا فَاحْفَظْهَا بِمَا تَحْفَظُ بِهِ عِبَادَكَ الصَّالِحِينَ

- **Quelle:** Sahih al-Bukhari 6320 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6320)
- **Anlass (en):** Lying down to sleep, after shaking out the bed
- **Anlass (de):** Beim Hinlegen zum Schlafen, nachdem man das Bett ausgeschüttelt hat
- **Anlass (ar):** إذا أوى إلى فراشه بعد أن ينفضه
- **Bedeutung (en):** In Your name, my Lord, I lay down my side, and by You I raise it. If You take my soul, have mercy on it; and if You send it back, protect it as You protect Your righteous servants.
- **Bedeutung (de):** In Deinem Namen, mein Herr, lege ich meine Seite nieder, und durch Dich erhebe ich sie. Wenn Du meine Seele zurückhältst, so erbarme Dich ihrer; und wenn Du sie zurückschickst, so behüte sie, wie Du Deine rechtschaffenen Diener behütest.
- **Gezeigt in:** Tageszeit isha
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.29 `aslamtu` — Going to bed, after wudu, on the right side — the last words before sleep

> اللَّهُمَّ أَسْلَمْتُ وَجْهِي إِلَيْكَ، وَفَوَّضْتُ أَمْرِي إِلَيْكَ، وَأَلْجَأْتُ ظَهْرِي إِلَيْكَ، رَغْبَةً وَرَهْبَةً إِلَيْكَ، لاَ مَلْجَأَ وَلاَ مَنْجَا مِنْكَ إِلاَّ إِلَيْكَ، آمَنْتُ بِكِتَابِكَ الَّذِي أَنْزَلْتَ، وَبِنَبِيِّكَ الَّذِي أَرْسَلْتَ

- **Quelle:** Sahih al-Bukhari 6311 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:6311)
- **Anlass (en):** Going to bed, after wudu, on the right side — the last words before sleep
- **Anlass (de):** Vor dem Schlafen, nach der Waschung, auf der rechten Seite — die letzten Worte vor dem Schlaf
- **Anlass (ar):** عند النوم بعد الوضوء على الشق الأيمن — آخر ما يقول
- **Bedeutung (en):** O Allah, I have submitted my face to You, entrusted my affair to You and leaned my back on You, in hope of You and in awe of You. There is no refuge and no escape from You except to You. I believe in Your Book which You sent down and in Your Prophet whom You sent.
- **Bedeutung (de):** O Allah, ich habe mein Gesicht Dir ergeben, meine Angelegenheit Dir anvertraut und meinen Rücken an Dich gelehnt, in Hoffnung auf Dich und in Ehrfurcht vor Dir. Es gibt keine Zuflucht und keine Rettung vor Dir außer zu Dir. Ich glaube an Dein Buch, das Du herabgesandt hast, und an Deinen Propheten, den Du gesandt hast.
- **Gezeigt in:** Tageszeit isha
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.30 `qini` — Before sleeping, the right hand under the cheek

> اللَّهُمَّ قِنِي عَذَابَكَ يَوْمَ تَبْعَثُ عِبَادَكَ

- **Quelle:** Sunan Abi Dawud 5045 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:5045)
- **Anlass (en):** Before sleeping, the right hand under the cheek
- **Anlass (de):** Vor dem Schlafen, die rechte Hand unter der Wange
- **Anlass (ar):** عند النوم، واليد اليمنى تحت الخد
- **Bedeutung (en):** O Allah, protect me from Your punishment on the Day You raise Your servants.
- **Bedeutung (de):** O Allah, bewahre mich vor Deiner Strafe an dem Tag, an dem Du Deine Diener auferweckst.
- **Gezeigt in:** Tageszeit isha; Du'as durch den Tag: sleep
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.31 `afw` — The last ten nights of Ramadan — taught for Laylat al-Qadr

> اللَّهُمَّ إِنَّكَ عَفُوٌّ كَرِيمٌ تُحِبُّ الْعَفْوَ فَاعْفُ عَنِّي

- **Quelle:** Jami` at-Tirmidhi 3513 · Einstufung: Sahih · [vergleichen](https://sunnah.com/tirmidhi:3513)
- **Anlass (en):** The last ten nights of Ramadan — taught for Laylat al-Qadr
- **Anlass (de):** Die letzten zehn Nächte des Ramadan — gelehrt für Laylat al-Qadr
- **Anlass (ar):** العشر الأواخر من رمضان — علّمه لليلة القدر
- **Bedeutung (en):** O Allah, You are pardoning and generous, You love to pardon, so pardon me.
- **Bedeutung (de):** O Allah, Du bist vergebend und großzügig, Du liebst das Vergeben, so vergib mir.
- **Gezeigt in:** Hijri-Regel (Monat 9, Tag 20–30, maghrib/isha)
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.32 `afterSalah` — After every prayer, after asking forgiveness three times

> اللَّهُمَّ أَنْتَ السَّلاَمُ وَمِنْكَ السَّلاَمُ تَبَارَكْتَ ذَا الْجَلاَلِ وَالإِكْرَامِ

- **Quelle:** Sahih Muslim 591 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:591)
- **Anlass (en):** After every prayer, after asking forgiveness three times
- **Anlass (de):** Nach jedem Gebet, nachdem man dreimal um Vergebung gebeten hat
- **Anlass (ar):** بعد كل صلاة، بعد الاستغفار ثلاثًا
- **Bedeutung (en):** O Allah, You are Peace and from You is peace. Blessed are You, Owner of majesty and honour.
- **Bedeutung (de):** O Allah, Du bist der Friede, und von Dir kommt der Friede. Gesegnet bist Du, Herr der Majestät und der Ehre.
- **Gezeigt in:** nach dem Gebet; Du'as durch den Tag: out
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.33 `iftar` — On breaking the fast

> ذَهَبَ الظَّمَأُ وَابْتَلَّتِ الْعُرُوقُ وَثَبَتَ الأَجْرُ إِنْ شَاءَ اللَّهُ

- **Quelle:** Sunan Abi Dawud 2357 · Einstufung: Hasan · [vergleichen](https://sunnah.com/abudawud:2357)
- **Anlass (en):** On breaking the fast
- **Anlass (de):** Beim Fastenbrechen
- **Anlass (ar):** عند الإفطار
- **Bedeutung (en):** The thirst is gone, the veins are moistened, and the reward is sure, if Allah wills.
- **Bedeutung (de):** Der Durst ist vergangen, die Adern sind befeuchtet, und der Lohn ist sicher, so Allah will.
- **Gezeigt in:** Hijri-Regel (Monat 9, maghrib)
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.34 `hilal` — On seeing the new crescent

> اللَّهُمَّ أَهْلِلْهُ عَلَيْنَا بِالْيُمْنِ وَالإِيمَانِ وَالسَّلاَمَةِ وَالإِسْلاَمِ رَبِّي وَرَبُّكَ اللَّهُ

- **Quelle:** Jami` at-Tirmidhi 3451 · Einstufung: Sahih · [vergleichen](https://sunnah.com/tirmidhi:3451)
- **Anlass (en):** On seeing the new crescent
- **Anlass (de):** Beim Sehen der Mondsichel
- **Anlass (ar):** عند رؤية الهلال
- **Bedeutung (en):** O Allah, let it rise over us with blessing and faith, with safety and Islam. My Lord and your Lord is Allah.
- **Bedeutung (de):** O Allah, lass ihn über uns aufgehen mit Segen und Glauben, mit Sicherheit und Islam. Mein Herr und dein Herr ist Allah.
- **Gezeigt in:** Hijri-Regel (Tag 29–30, maghrib/isha); Hijri-Regel (Tag 1–2, maghrib/isha)
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.35 `arafah` — The day of Arafah — the best du’a, the best that he ﷺ and the prophets before him said

> لاَ إِلَهَ إِلاَّ اللَّهُ وَحْدَهُ لاَ شَرِيكَ لَهُ لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ

- **Quelle:** Jami` at-Tirmidhi 3585 · Einstufung: Hasan · [vergleichen](https://sunnah.com/tirmidhi:3585)
- **Anlass (en):** The day of Arafah — the best du’a, the best that he ﷺ and the prophets before him said
- **Anlass (de):** Der Tag von Arafah — das beste Du’a, das Beste, was er ﷺ und die Propheten vor ihm sagten
- **Anlass (ar):** يوم عرفة — خير الدعاء، وخير ما قاله ﷺ والنبيون من قبله
- **Bedeutung (en):** There is no god but Allah alone, without partner. His is the dominion and His the praise, and He has power over all things.
- **Bedeutung (de):** Es gibt keinen Gott außer Allah allein, ohne Teilhaber. Ihm gehört die Herrschaft und Ihm das Lob, und Er hat Macht über alle Dinge.
- **Gezeigt in:** Hijri-Regel (Monat 12, Tag 9–9)
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.36 `amsayna` — In the evening — and in the morning, beginning “We have reached the morning”

> أَمْسَيْنَا وَأَمْسَى الْمُلْكُ لِلَّهِ وَالْحَمْدُ لِلَّهِ لاَ إِلَهَ إِلاَّ اللَّهُ وَحْدَهُ لاَ شَرِيكَ لَهُ اللَّهُمَّ إِنِّي أَسْأَلُكَ مِنْ خَيْرِ هَذِهِ اللَّيْلَةِ وَخَيْرِ مَا فِيهَا وَأَعُوذُ بِكَ مِنْ شَرِّهَا وَشَرِّ مَا فِيهَا اللَّهُمَّ إِنِّي أَعُوذُ بِكَ مِنَ الْكَسَلِ وَالْهَرَمِ وَسُوءِ الْكِبَرِ وَفِتْنَةِ الدُّنْيَا وَعَذَابِ الْقَبْرِ

- **Quelle:** Sahih Muslim 2723 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2723)
- **Anlass (en):** In the evening — and in the morning, beginning “We have reached the morning”
- **Anlass (de):** Am Abend — und am Morgen, beginnend mit „Wir haben den Morgen erreicht“
- **Anlass (ar):** إذا أمسى — وإذا أصبح قال: أصبحنا وأصبح الملك لله
- **Bedeutung (en):** We have reached the evening and the dominion belongs to Allah, and praise is for Allah. There is no god but Allah alone, without partner. O Allah, I ask You for the good of this night and the good of what is in it, and I seek refuge in You from its evil and the evil of what is in it. O Allah, I seek refuge in You from laziness, from feeble old age, from the evils of old age, from the trials of this world and from the punishment of the grave.
- **Bedeutung (de):** Wir haben den Abend erreicht, und die Herrschaft gehört Allah, und das Lob gebührt Allah. Es gibt keinen Gott außer Allah allein, ohne Teilhaber. O Allah, ich bitte Dich um das Gute dieser Nacht und das Gute dessen, was in ihr ist, und ich suche Zuflucht bei Dir vor ihrem Übel und dem Übel dessen, was in ihr ist. O Allah, ich suche Zuflucht bei Dir vor Trägheit, vor Altersschwäche, vor den Übeln des hohen Alters, vor den Versuchungen der Welt und vor der Strafe des Grabes.
- **Gezeigt in:** Adhkar Abend; Du'as durch den Tag: evening
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.37 `fatir` — Morning, evening and on lying down — taught to Abu Bakr

> اللَّهُمَّ فَاطِرَ السَّمَوَاتِ وَالأَرْضِ عَالِمَ الْغَيْبِ وَالشَّهَادَةِ رَبَّ كُلِّ شَىْءٍ وَمَلِيكَهُ أَشْهَدُ أَنْ لاَ إِلَهَ إِلاَّ أَنْتَ أَعُوذُ بِكَ مِنْ شَرِّ نَفْسِي وَشَرِّ الشَّيْطَانِ وَشِرْكِهِ

- **Quelle:** Sunan Abi Dawud 5067 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:5067)
- **Anlass (en):** Morning, evening and on lying down — taught to Abu Bakr
- **Anlass (de):** Morgens, abends und beim Schlafengehen — Abu Bakr gelehrt
- **Anlass (ar):** إذا أصبح وإذا أمسى وإذا أخذ مضجعه — علّمه أبا بكر
- **Bedeutung (en):** O Allah, Originator of the heavens and the earth, Knower of the unseen and the seen, Lord and Sovereign of everything: I bear witness that there is no god but You. I seek refuge in You from the evil of my own self, and from the evil of Satan and the association with You that he calls to.
- **Bedeutung (de):** O Allah, Schöpfer der Himmel und der Erde, Kenner des Verborgenen und des Offenbaren, Herr und Herrscher aller Dinge: Ich bezeuge, dass es keinen Gott gibt außer Dir. Ich suche Zuflucht bei Dir vor dem Übel meiner eigenen Seele und vor dem Übel des Satans und der Beigesellung, zu der er ruft.
- **Gezeigt in:** Adhkar Morgen; Adhkar Abend; Du'as durch den Tag: sleep
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.38 `afiya` — Morning and evening — he ﷺ never left these du’as

> اللَّهُمَّ إِنِّي أَسْأَلُكَ الْعَفْوَ وَالْعَافِيَةَ فِي الدُّنْيَا وَالآخِرَةِ اللَّهُمَّ إِنِّي أَسْأَلُكَ الْعَفْوَ وَالْعَافِيَةَ فِي دِينِي وَدُنْيَاىَ وَأَهْلِي وَمَالِي اللَّهُمَّ اسْتُرْ عَوْرَاتِي وَآمِنْ رَوْعَاتِي وَاحْفَظْنِي مِنْ بَيْنِ يَدَىَّ وَمِنْ خَلْفِي وَعَنْ يَمِينِي وَعَنْ شِمَالِي وَمِنْ فَوْقِي وَأَعُوذُ بِكَ أَنْ أُغْتَالَ مِنْ تَحْتِي

- **Quelle:** Sunan Ibn Majah 3871 · Einstufung: Sahih · [vergleichen](https://sunnah.com/ibnmajah:3871)
- **Anlass (en):** Morning and evening — he ﷺ never left these du’as
- **Anlass (de):** Morgens und abends — er ﷺ ließ diese Bittgebete nie aus
- **Anlass (ar):** حين يمسي وحين يصبح — لم يكن ﷺ يدع هؤلاء الدعوات
- **Bedeutung (en):** O Allah, I ask You for pardon and well-being in this world and the Hereafter. O Allah, I ask You for pardon and well-being in my religion and my worldly life, my family and my wealth. O Allah, cover my faults and calm my fears, and guard me from before me and behind me, from my right and my left and from above me, and I seek refuge in You from being taken unawares from beneath me.
- **Bedeutung (de):** O Allah, ich bitte Dich um Verzeihung und Wohlergehen im Diesseits und im Jenseits. O Allah, ich bitte Dich um Verzeihung und Wohlergehen in meiner Religion und meinem weltlichen Leben, in meiner Familie und meinem Besitz. O Allah, bedecke meine Blößen und beruhige meine Ängste, und behüte mich von vorn und von hinten, von rechts und von links und von oben, und ich suche Zuflucht bei Dir davor, von unten her überwältigt zu werden.
- **Gezeigt in:** Adhkar Morgen; Adhkar Abend
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.39 `juwayriya` — After the Fajr prayer, three times — four words that outweigh a morning of dhikr

> سُبْحَانَ اللَّهِ وَبِحَمْدِهِ عَدَدَ خَلْقِهِ وَرِضَا نَفْسِهِ وَزِنَةَ عَرْشِهِ وَمِدَادَ كَلِمَاتِهِ

- **Quelle:** Sahih Muslim 2726 · Einstufung: Sahih · [vergleichen](https://sunnah.com/muslim:2726)
- **Anzahl laut Hadith:** 3×
- **Anlass (en):** After the Fajr prayer, three times — four words that outweigh a morning of dhikr
- **Anlass (de):** Nach dem Fadschr-Gebet, dreimal — vier Worte, die einen Morgen voller Dhikr aufwiegen
- **Anlass (ar):** بعد صلاة الصبح — أربع كلمات ثلاث مرات
- **Bedeutung (en):** Glory be to Allah, and praise be to Him — as many times as the number of His creation, as much as pleases Him, as heavy as His Throne, and as much as the ink of His words.
- **Bedeutung (de):** Gepriesen sei Allah, und Lob sei Ihm — so oft wie die Zahl Seiner Geschöpfe, so viel, wie Ihm wohlgefällt, so schwer wie Sein Thron und so viel wie die Tinte Seiner Worte.
- **Gezeigt in:** Adhkar Morgen; Du'as durch den Tag: morning
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.40 `home` — On leaving home

> بِسْمِ اللَّهِ تَوَكَّلْتُ عَلَى اللَّهِ لاَ حَوْلَ وَلاَ قُوَّةَ إِلاَّ بِاللَّهِ

- **Quelle:** Sunan Abi Dawud 5095 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:5095)
- **Anlass (en):** On leaving home
- **Anlass (de):** Beim Verlassen des Hauses
- **Anlass (ar):** إذا خرج من بيته
- **Bedeutung (en):** In the name of Allah; I put my trust in Allah; there is no might and no power except through Allah.
- **Bedeutung (de):** Im Namen Allahs; ich vertraue auf Allah; es gibt keine Macht und keine Kraft außer durch Allah.
- **Gezeigt in:** Du'as durch den Tag: out
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.41 `homeRefuge` — On leaving home — he ﷺ raised his eyes to the sky

> اللَّهُمَّ إِنِّي أَعُوذُ بِكَ أَنْ أَضِلَّ أَوْ أُضَلَّ أَوْ أَزِلَّ أَوْ أُزَلَّ أَوْ أَظْلِمَ أَوْ أُظْلَمَ أَوْ أَجْهَلَ أَوْ يُجْهَلَ عَلَىَّ

- **Quelle:** Sunan Abi Dawud 5094 · Einstufung: Sahih · [vergleichen](https://sunnah.com/abudawud:5094)
- **Anlass (en):** On leaving home — he ﷺ raised his eyes to the sky
- **Anlass (de):** Beim Verlassen des Hauses — er ﷺ hob den Blick zum Himmel
- **Anlass (ar):** إذا خرج من بيته — رفع ﷺ طرفه إلى السماء
- **Bedeutung (en):** O Allah, I seek refuge in You from going astray or being led astray, from slipping or being made to slip, from wronging or being wronged, from acting foolishly or being treated foolishly.
- **Bedeutung (de):** O Allah, ich suche Zuflucht bei Dir davor, in die Irre zu gehen oder in die Irre geführt zu werden, zu straucheln oder zu Fall gebracht zu werden, Unrecht zu tun oder Unrecht zu erleiden, töricht zu handeln oder töricht behandelt zu werden.
- **Gezeigt in:** Du'as durch den Tag: out
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### 2.42 `taarra` — On waking in the night — whoever then asks forgiveness or makes du’a is answered

> لاَ إِلَهَ إِلاَّ اللَّهُ وَحْدَهُ لاَ شَرِيكَ لَهُ، لَهُ الْمُلْكُ، وَلَهُ الْحَمْدُ، وَهُوَ عَلَى كُلِّ شَىْءٍ قَدِيرٌ. الْحَمْدُ لِلَّهِ، وَسُبْحَانَ اللَّهِ، وَلاَ إِلَهَ إِلاَّ اللَّهُ، وَاللَّهُ أَكْبَرُ، وَلاَ حَوْلَ وَلاَ قُوَّةَ إِلاَّ بِاللَّهِ

- **Quelle:** Sahih al-Bukhari 1154 · Einstufung: Sahih · [vergleichen](https://sunnah.com/bukhari:1154)
- **Anlass (en):** On waking in the night — whoever then asks forgiveness or makes du’a is answered
- **Anlass (de):** Beim Aufwachen in der Nacht — wer danach um Vergebung bittet oder ein Du’a spricht, wird erhört
- **Anlass (ar):** إذا استيقظ من الليل — ثم استغفر أو دعا استُجيب له
- **Bedeutung (en):** There is no god but Allah alone, without partner. His is the dominion and His the praise, and He has power over all things. Praise be to Allah, glory be to Allah, there is no god but Allah, Allah is the Greatest, and there is no might and no power except through Allah.
- **Bedeutung (de):** Es gibt keinen Gott außer Allah allein, ohne Teilhaber. Ihm gehört die Herrschaft und Ihm das Lob, und Er hat Macht über alle Dinge. Das Lob gebührt Allah, gepriesen sei Allah, es gibt keinen Gott außer Allah, Allah ist größer, und es gibt keine Macht und keine Kraft außer durch Allah.
- **Gezeigt in:** Du'as durch den Tag: night
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

## 3. Überlieferungen, die keine Du'as sind

### `shaban` — Sahih al-Bukhari 1969 (Sahih)

> كَانَ رَسُولُ اللَّهِ صلى الله عليه وسلم يَصُومُ حَتَّى نَقُولَ لاَ يُفْطِرُ، وَيُفْطِرُ حَتَّى نَقُولَ لاَ يَصُومُ. فَمَا رَأَيْتُ رَسُولَ اللَّهِ صلى الله عليه وسلم اسْتَكْمَلَ صِيَامَ شَهْرٍ إِلاَّ رَمَضَانَ، وَمَا رَأَيْتُهُ أَكْثَرَ صِيَامًا مِنْهُ فِي شَعْبَانَ

- **Erzähler (en / de / ar):** Aisha said: / Aischa sagte: / قالت عائشة رضي الله عنها:
- **Bedeutung (en):** The Messenger of Allah ﷺ would fast until we said he would not stop fasting, and leave fasting until we said he would not fast. I never saw the Messenger of Allah ﷺ fast a whole month except Ramadan, and I never saw him fast more in any month than in Sha’ban.
- **Bedeutung (de):** Der Gesandte Allahs ﷺ fastete, bis wir sagten, er werde nicht mehr aufhören, und ließ das Fasten, bis wir sagten, er werde nicht mehr fasten. Ich sah den Gesandten Allahs ﷺ nie einen ganzen Monat fasten außer im Ramadan, und ich sah ihn in keinem Monat mehr fasten als im Schaʿban.
- **Quelle:** [vergleichen](https://sunnah.com/bukhari:1969) · Gezeigt im Ramadan-Hinweis auf "Heute"
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

## 4. Morgen- und Abend-Adhkar: Reihenfolge und Anzahl

**Morgen**

| # | Inhalt | Anzahl | Quelle für Zeit und Anzahl |
|---|---|---|---|
| 1 | Koran 112:1–4 | 3× | Sunan Abi Dawud 5082 (Hasan) |
| 2 | Koran 113:1–5 | 3× | Sunan Abi Dawud 5082 (Hasan) |
| 3 | Koran 114:1–6 | 3× | Sunan Abi Dawud 5082 (Hasan) |
| 4 | `morning` | 1× | Jami` at-Tirmidhi 3391 |
| 5 | `sayyid` | 1× | Sahih al-Bukhari 6306 |
| 6 | `fatir` | 1× | Sunan Abi Dawud 5067 |
| 7 | `afiya` | 1× | Sunan Ibn Majah 3871 |
| 8 | `bismillah` | 3× | Sunan Abi Dawud 5088 |
| 9 | `afterFajr` | 1× | Sunan Ibn Majah 925 |
| 10 | `juwayriya` | 3× | Sahih Muslim 2726 |
| 11 | `tahlil100` | 100× | Sahih al-Bukhari 6403 |
| 12 | `subhan100` | 100× | Sahih Muslim 2692 |

**Abend**

| # | Inhalt | Anzahl | Quelle für Zeit und Anzahl |
|---|---|---|---|
| 1 | Koran 112:1–4 | 3× | Sunan Abi Dawud 5082 (Hasan) |
| 2 | Koran 113:1–5 | 3× | Sunan Abi Dawud 5082 (Hasan) |
| 3 | Koran 114:1–6 | 3× | Sunan Abi Dawud 5082 (Hasan) |
| 4 | `amsayna` | 1× | Sahih Muslim 2723 |
| 5 | `eveningBi` | 1× | Jami` at-Tirmidhi 3391 |
| 6 | `sayyid` | 1× | Sahih al-Bukhari 6306 |
| 7 | `fatir` | 1× | Sunan Abi Dawud 5067 |
| 8 | `afiya` | 1× | Sunan Ibn Majah 3871 |
| 9 | `bismillah` | 3× | Sunan Abi Dawud 5088 |
| 10 | `words` | 1× | Sahih Muslim 2709 |
| 11 | `subhan100` | 100× | Sahih Muslim 2692 |
| 12 | Koran 2:285–286 | 1× | Sahih al-Bukhari 5009 (Sahih) |

Fragen: Stimmt die Reihenfolge so (die Hadithe geben keine feste Reihenfolge vor)? Stimmen die Anzahlen? Sind die drei Suren (Ikhlas, Falaq, Nas) mit Abu Dawud 5082 (hasan) für Morgen und Abend ausreichend belegt?

- Entscheidung Morgen: ☐ in Ordnung · ☐ ändern: ______
- Entscheidung Abend: ☐ in Ordnung · ☐ ändern: ______

## 5. Du'as durch den Tag (Tasbih-Reiter)

| Zeit | Inhalt |
|---|---|
| wake | `wake` |
| morning | `afterFajr`, `juwayriya`, `morning`, `bismillah` |
| out | `home`, `homeRefuge`, `afterSalah` |
| evening | `amsayna`, `eveningBi`, `words` |
| sleep | `sleep`, `qini`, `fatir` |
| night | `taarra`, Koran 2:285–286 |

Die Grenzen der Zeiten rechnet die App aus den Gebetszeiten (Aufwachen ±30 min um Fajr, Morgen bis Duha, "unterwegs" bis Asr, Abend bis Isha, Schlaf bis zur Mitte der Nacht). Frage: Ist die Zuordnung der einzelnen Du'as zu diesen Zeiten fachlich richtig?

- Entscheidung: ☐ in Ordnung · ☐ ändern: ______

## 6. Hinweise zur Sunnah der Gebetszeiten (Paraphrase, kein Hadith-Wortlaut)

Diese Texte sind für Athar formuliert und stehen im Block "Jetzt" auf "Heute". Prüfen: Gibt der Satz die genannte Stelle richtig wieder? Stimmt die Nummer?

### `fajr` — Bukhari 578

- **en:** The Prophet ﷺ prayed Fajr early, while it was still dark.
- **de:** Der Prophet ﷺ betete Fadschr früh, noch in der Dunkelheit.
- **ar:** كان النبي ﷺ يصلي الفجر مبكرًا والظلام باقٍ.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `dhuhr` — Bukhari 533

- **en:** In fierce heat, wait until it cools a little.
- **de:** Bei großer Hitze: warten, bis es etwas kühler wird.
- **ar:** في شدة الحر يُستحب تأخير الظهر حتى يخف الحر.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `asr` — Muslim 612

- **en:** Pray while the sun is still bright, before it turns yellow.
- **de:** Beten, solange die Sonne noch hell ist, bevor sie gelb wird.
- **ar:** تُصلّى والشمس ما زالت بيضاء قبل أن تصفر.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `maghrib` — Bukhari 559

- **en:** Pray it soon after sunset, while there is still light.
- **de:** Bald nach Sonnenuntergang beten, solange es noch hell ist.
- **ar:** تُصلّى بعد الغروب بقليل والضوء باقٍ.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `isha` — Bukhari 571

- **en:** A later Isha is better, if it is not a hardship.
- **de:** Ein späteres Ischa ist besser, wenn es nicht schwerfällt.
- **ar:** تأخير العشاء أفضل إن لم يكن فيه مشقة.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `duha` — Muslim 720

- **en:** Two rak‘ahs of Duha stand for a charity for every joint.
- **de:** Zwei Rakaat Duha gelten als Spende für jedes Gelenk.
- **ar:** ركعتان من الضحى تكفيان عن الصدقة عن كل مفصل.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `night` — Bukhari 1145

- **en:** In the last third of the night our Lord descends and asks who is calling on Him.
- **de:** Im letzten Drittel der Nacht steigt unser Herr herab und fragt, wer Ihn anruft.
- **ar:** في الثلث الأخير من الليل ينزل ربنا ويجيب من يدعوه.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `pause` — Muslim 831

- **en:** No prayer while the sun rises or stands at its zenith; the next time is close.
- **de:** Kein Gebet, während die Sonne aufgeht oder im Zenit steht; die nächste Zeit ist nah.
- **ar:** لا صلاة وقت شروق الشمس ولا وقت استوائها، والوقت التالي قريب.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

### `iqama` — Bukhari 624

- **en:** The hadith set no fixed minutes; between adhan and iqama there is room for a voluntary prayer.
- **de:** Die Hadithe nennen keine feste Minutenzahl; zwischen Adhan und Iqama ist Raum für ein freiwilliges Gebet.
- **ar:** لا تحدد الأحاديث دقائق ثابتة، وبين الأذان والإقامة متسع لصلاة نافلة.
- **Entscheidung:** ☐ in Ordnung · ☐ ändern: ______

## 7. Kalendertage

Nur Kalenderfakten, keine Aufforderung. Prüfen: Datum, Name, Formulierung.

| Schlüssel | Hijri | en | de | ar | Hinweis (en) |
|---|---|---|---|---|---|
| new-year | 1.1. | Islamic New Year | Islamisches Neujahr | رأس السنة الهجرية | Start of the Hijri year. |
| ashura | 10.1. | Ashura | Aschura | عاشوراء | 10th of Muharram. |
| mawlid | 12.3. | Mawlid al-Nabi | Mawlid an-Nabi | المولد النبوي | Birth date of the Prophet ﷺ. Observance of this date is debated among scholars. |
| ramadan-start | 1.9. | Start of Ramadan | Beginn des Ramadan | بداية رمضان | Subject to moon sighting; the calculated date may shift by a day. |
| laylat-al-qadr | 27.9. | Laylat al-Qadr (commonly observed) | Laylat al-Qadr (üblich beobachtet) | ليلة القدر (المعتاد إحياؤها) | The exact night is not specified in tradition — commonly the 27th. |
| eid-al-fitr | 1.10. | Eid al-Fitr | Eid al-Fitr | عيد الفطر | 1st of Shawwal, end of Ramadan. |
| eid-al-adha | 10.12. | Eid al-Adha | Eid al-Adha | عيد الأضحى | 10th of Dhu al-Hijjah, during Hajj. |

- Entscheidung: ☐ in Ordnung · ☐ ändern: ______

## 8. Du'as der Propheten (Koran)

Der Text der Verse ist unverändert aus Tanzil/QuranEnc und wird hier nicht geprüft. Geprüft werden die **Auswahl** (siehe Kriterien) und die kurzen Listenüberschriften.

**Kriterien:** Worte, die der Koran vom Propheten selbst als Bitte an seinen Herrn zitiert, oder die er "Ruf" nennt und beantwortet (Ayyub, Yunus). Dazu was Allah dem Propheten zu sagen aufträgt (Nuh 23:29; Muhammad ﷺ 17:80, 20:114, 23:93–94, 23:97–98, 23:118, 21:112) und 2:201 (nach Bukhari 6389 das Du'a, das er am häufigsten sprach). Nicht aufgenommen: Klagen ohne Bitte (Ya'qub 12:86), Berichte in dritter Person (Musa 44:22), Versprechen (Musa 28:17), die Bitte um ein Zeichen oder um Allah zu sehen (Ibrahim 2:260, Zakariyya 3:41/19:10, Musa 7:143), was jedem Gläubigen zu sagen aufgetragen ist (17:24), Isas Worte am Jüngsten Tag (5:118).

| Prophet | Verse | Überschrift (en / de / ar) |
|---|---|---|
| Adam (آدم عليه السلام) | 7:23 | After the tree in the Garden / Nach dem Baum im Garten / بعد الشجرة في الجنة |
| Nuh (Noah) (نوح عليه السلام) | 71:28, 11:47, 23:26, 23:29, 26:117–118, 54:10, 71:24, 71:26–27 | After calling his people for so long / Nach so langem Rufen / بعد دعوة قومه طويلًا |
| Ayyub (Job) (أيوب عليه السلام) | 21:83 | When harm touched him / Als ihn Leid traf / حين مسّه الضر |
| Ibrahim (Abraham) (إبراهيم عليه السلام) | 14:40–41, 2:126, 2:127–129, 14:35–36, 26:83–89, 37:100, 60:4–5 | By the Sacred House / Beim heiligen Haus / عند البيت المحرّم |
| Lut (Lot) (لوط عليه السلام) | 26:169, 29:30 | Detesting what his people did / Voll Abscheu vor dem Tun seines Volkes / حين قلى عمل قومه |
| Yunus (Jonah) (يونس عليه السلام) | 21:87 | In the darknesses / In den Finsternissen / في الظلمات |
| Musa (Moses) (موسى عليه السلام) | 20:25–35, 5:25, 7:151, 7:155–156, 10:88, 26:12–13, 28:16, 28:21, 28:24, 28:33–34 | Sent to Pharaoh / Gesandt zu Pharao / حين أُرسل إلى فرعون |
| Yusuf (Joseph) (يوسف عليه السلام) | 12:101, 12:33 | Reunited with his family / Wieder bei seiner Familie / حين اجتمع بأهله |
| Shu’ayb (شعيب عليه السلام) | 7:89 | Threatened with exile / Mit Vertreibung bedroht / حين هُدِّد بالإخراج |
| Sulayman (Solomon) (سليمان عليه السلام) | 27:19, 38:35 | In the valley of the ants / Im Tal der Ameisen / في وادي النمل |
| Zakariyya (Zechariah) (زكريا عليه السلام) | 21:89, 3:38, 19:4–6 | Without an heir / Ohne Erben / حين لم يكن له وارث |
| Isa (Jesus) (عيسى عليه السلام) | 5:114 | The table from heaven / Der Tisch vom Himmel / المائدة من السماء |
| Muhammad ﷺ (محمد ﷺ) | 2:201, 17:80, 20:114, 21:112, 23:93–94, 23:97–98, 23:118 | The du’a he made most often / Sein häufigstes Bittgebet / أكثر دعائه |

- Entscheidung Auswahl: ☐ in Ordnung · ☐ ändern: ______
- Entscheidung Überschriften: ☐ in Ordnung · ☐ ändern: ______

## 9. Nach der Prüfung

1. Änderungen am Wortlaut oder an der Auswahl macht der Entwickler in `scripts/duas/` (Quelle) und erzeugt `data/duas.ts` neu; Bedeutungen und Anlässe stehen in `gen.py`.
2. Sind en, de und ar freigegeben, werden `MEANINGS_APPROVED` (Adhkar, Überlieferungen) und die Entwurfs-Hinweise in der App entfernt. Die Hinweise für pl, tr, ru, bs, ur bleiben, bis diese Sprachen von Muttersprachlern korrigiert sind.
3. Name, Datum und Ergebnis der Prüfung werden hier eingetragen.

| Prüfer / Prüferin | Qualifikation | Datum | Ergebnis |
|---|---|---|---|
| | | | |
