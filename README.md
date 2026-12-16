# Musicomancy

![A keyboard labelled with the twelve lǜ, and the D Dorian scale written as hexagram 49](musicomancy-card.png)

Music written in the signs of divination: a notation game in one self-contained web page (English / 中文).

**Live demo:** https://koprophagos.neocities.org/musicomancy

Open `index.html` in any browser to run it offline. No installation, no build step. (The typefaces come from Google Fonts when the machine is online; offline the page falls back to system fonts.)

The tool on the page is called **Yìxuán Lǜpǔ 易玄律譜**, “pitch notation after the *Yì* and the *Xuán*”. It writes scales as the sixty-four hexagrams of the *Zhōuyì* 周易 and stacked chords as the tetragrams of Yáng Xióng’s 揚雄 *Tàixuán* 太玄, and hangs the rest of the cosmological furniture on them: planets for the degrees, zodiac signs for the twelve *lǜ* 律, lunar lodges and the nine provinces for the chords.

It is a game played with real materials. Every interval, frequency and count on the page is computed and can be checked; the correspondences themselves are inventions and are marked as such.

## The notation in brief

| Line | From | Interval | Used for |
|---|---|---|---|
| *yáng* 陽 (red) | *Zhōuyì* | major second | scale steps |
| *yīn* 陰 (red) | *Zhōuyì* | minor second | scale steps |
| *tiān* 天 (blue) | *Tàixuán* | perfect fourth | chord intervals |
| *dì* 地 (blue) | *Tàixuán* | major third | chord intervals |
| *rén* 人 (blue) | *Tàixuán* | minor third | chord intervals |

Lines are read from the bottom up; each line is the interval between two neighbouring notes. Six lines give a seven-note scale (the seventh step back to the octave is implied), so the 64 hexagrams are the 64 ways of stacking six major or minor seconds. Two, three or four *Tàixuán* lines give triads (9), seventh chords (27) and ninth chords (81).

## What is inside

| Tab | What it does |
|---|---|
| Analyse | A three-octave keyboard (C3 to B5) with sound. Click notes, or type note names, a chord symbol or a mode. The page names the set as a hexagram, a tetragram, a lodge or a province, draws its lines and lists the hexagrams (scales) that contain it. |
| Lead sheet | Type a lead sheet on the computer keyboard. Chords after a mode get a degree, their notes outside the mode and a chord scale, each with its name and lines. |
| 64 *guà* 卦 | All sixty-four hexagrams as seven-note scales on a chosen tonic, in King Wén or *xiāntiān* 先天 order. |
| *Tàixuán* 太玄 | Nine provinces (triads), twenty-seven lunar lodges (seventh chords) and the eighty-one *shǒu* 首 (ninth chords) on a chosen root. |
| 12 *lǜ* 律 | The twelve pitches by *sānfēn sǔnyì* 三分損益 from Huángzhōng 黃鐘 = C = 256 Hz, with the degree names, their planets and signs, and the same names under three tunings. |
| Key | How to read the lines and marks, the table of correspondences, notes on the choices made, and the arithmetic. |
| Easter egg | The 3⁵ = 243 ways of cutting the five whole tones of Ṣafī al-Dīn al-Urmawī’s seventeen-note octave, laid out as the 243 *biǎo* 表 of the *Tàixuán*, with what each splitting gains and loses. |

Two settings sit at the top of the page.

- **Tuning**: *sānfēn sǔnyì* (Pythagorean), twelve-tone equal temperament, or just intonation from the tonic.
- **Huángzhōng =** any of the twelve notes; C = 256 Hz is the default. The notes on the keyboard stay where they are; the *lǜ* names move, and the branches, stations and signs move with them.

## What is from the sources and what is invented

**From the sources**

- The twelve *lǜ* by *sānfēn sǔnyì*, in the order of the *shēngzhōngfēn* 生鐘分 of the *Shǐjì* 史記, “Lǜshū” 律書. Frequency = 256 × 3ᵇ × 2ᵃ.
- The names and numbering of the sixty-four hexagrams and of the eighty-one *shǒu*; the King Wén and *xiāntiān* orders; Yáng Xióng’s own order of the *shǒu*.
- The four levels *fāng* 方, *zhōu* 州, *bù* 部, *jiā* 家 of a tetragram, and the further division into 243 *biǎo* 表 and 729 *zàn* 贊, as listed in the *Hànshū* 漢書, “Biography of Yáng Xióng”.
- The nine provinces and their directions as given in the *Huáinánzǐ* 淮南子, “Dìxíng” 墬形.
- Each link of the chain from *lǜ* to zodiac sign: the *lǜ* of each month and its branch (*Shǐjì*, “Lǜshū”: Huángzhōng, eleventh month, *zǐ* 子), the station of each branch (*Jìnshū* 晉書, “Tiānwén zhì” 天文志: Xuánxiāo 玄枵 for *zǐ*), and the sign of each station as named in *qīzhèng sìyú* 七政四餘 astrology and the Ming and Qing calendar books (Xuánxiāo = Aquarius). So Huángzhōng = *zǐ* = Xuánxiāo = Aquarius, Dàlǚ = *chǒu* = Xīngjì = Capricorn, and so on backwards through the zodiac. There is a second classical reckoning, by where the sun stands in the month of each *lǜ* (Zhèng Xuán 鄭玄 on the *Zhōulǐ*, Dàshī), which puts Huángzhōng in Capricorn and runs forwards; the two differ by one *liùhé* 六合 pairing. The page uses the first and says so in the Key.
- Ṣafī al-Dīn’s division of the whole tone into two limmas and a comma (256/243, 256/243, 531441/524288) and the seventeen-note octave that results, in the usual reconstruction as a chain of fifths: four above the starting note and twelve below.

**Invented here**

- Reading *yáng* and *yīn* as major and minor seconds, and *tiān*, *dì*, *rén* as fourth, major third and minor third.
- Which lodge, province or *shǒu* goes with which chord. The lodge Jiǎo 角 is left out because it shares its name with the degree *jué* 角, and Jǐng 井 is called Dōngjǐng 東井 to keep it apart from the hexagram Jǐng.
- The planets, asteroids, lunar nodes and zodiac signs attached to the degrees and the *lǜ*.
- The pitch standard. Huángzhōng = C = 256 Hz by default, so that A = 432 Hz in the Pythagorean series. It can be moved to any of the twelve notes; every setting takes its frequency from the one chain of fifths that runs through C = 256 and A = 432 Hz (D♭ 269.70, D 288, E♭ 303.41, E 319.64, F 341.33, G♭ 359.59, G 384, A♭ 404.54, A 432, B♭ 455.11, B 479.46), at a place from which eleven fifths upward still reach that A, so A stays at 432 Hz throughout. Four of the settings have a tradition behind them: C is the usual convention in modern writing; F goes back to Amiot (1779), who wrote the five notes from *gōng* as fa, sol, la, ut, ré; D follows Japanese theory, where Huángzhōng answers to *ichikotsu* 壱越; and A is the note that in Japan itself bears the name 黃鐘 (*ōshiki*), after the mode *ōshikichō* that ends on it (Hynes-Tawa 2021, n. 19, on both D and A). The rest are there for the sake of “what if”. The numbers are chosen for being round. The actual pitch of Huángzhōng changed from dynasty to dynasty and nothing is claimed about it.
- A fifth line under the tetragram for the *biǎo*. The *Tàixuán* has no such line. Matching *tiān*, *dì*, *rén* with the three ways of cutting a whole tone is likewise this page’s own idea; Ṣafī al-Dīn used only the first.

## On the name

*Musicomancy* is put together from Greek *mousikē* (music) and *manteia* (divination) on the pattern of *bibliomancy*: divination by music. It is a name made for this project, not an established term.

Divining by pitch does have precedents in the Chinese sources. In the *Zhōulǐ* 周禮 the Grand Music Master 大師 takes up the pitch pipes, listens to the sound of the army and announces good or ill fortune (執同律以聽軍聲，而詔吉凶). In the *Zuǒzhuàn* 左傳 (Xiāng 襄 18) Shī Kuàng 師曠 sings a northern air and a southern one, finds the southern one weak and full of the sound of death, and concludes that Chǔ 楚 will achieve nothing. The *nàyīn* 納音 of the sexagenary cycle likewise gives each stem-and-branch pair one of the five notes.

This page foretells nothing. It borrows the signs of divination to write music down.

## References

- *Zhōuyì* 周易.
- Yáng Xióng 揚雄. *Tàixuán jīng* 太玄經. English translation: Michael Nylan, *The Canon of Supreme Mystery* (Albany: State University of New York Press, 1993).
- Bān Gù 班固. *Hànshū* 漢書, juàn 87, “Yáng Xióng zhuàn” 揚雄傳.
- Sīmǎ Qiān 司馬遷. *Shǐjì* 史記, juàn 25, “Lǜshū” 律書.
- *Huáinánzǐ* 淮南子, “Dìxíng xùn” 墬形訓.
- *Zhōulǐ* 周禮, “Chūnguān” 春官, Dàshī 大師, with the commentary of Zhèng Xuán 鄭玄; *Zuǒzhuàn* 左傳, Xiāng 襄 18.
- *Jìnshū* 晉書, juàn 11, “Tiānwén zhì shàng” 天文志上 (the twelve stations and their branches).
- Amiot, Joseph-Marie. 1779. *Mémoire sur la musique des Chinois, tant anciens que modernes*. Paris: Nyon.
- Hynes-Tawa, Liam. 2021. “Tonic, Final, Kyū: Tonal Mappings in the Meiji Period and Beyond.” *Analytical Approaches to World Music* 9 (1).
- Ṣafī al-Dīn al-Urmawī. *Kitāb al-Adwār* and *al-Risāla al-Sharafiyya* (thirteenth century). French translation in Rodolphe d’Erlanger, *La musique arabe*, vol. 3 (Paris: Geuthner, 1938).
- Wright, Owen. 1978. *The Modal System of Arab and Persian Music, A.D. 1250–1300*. Oxford: Oxford University Press.

## Citing

See `CITATION.cff` (GitHub shows it as “Cite this repository”). Archived releases on Zenodo receive a DOI.

## Licence

Code: MIT (see `LICENSE`). Nothing from the cited publications is included beyond short quotations, factual data and references.

Built with the help of Claude (Anthropic).

---

### 中文簡介

Musicomancy，以樂為占的一場遊戲：單一網頁，中英雙語，預設英文，頁首可切換。頁內的工具叫《易玄律譜》，用《周易》六十四卦記七聲音階（陽 = 大二度，陰 = 小二度），用《太玄》的爻記疊置和弦（天 = 純四度，地 = 大三度，人 = 小三度）；九州配三和弦，二十八宿（去角）配七和弦，八十一首配九和弦。五正聲配五星，五清聲配四顆小行星與黑月，二變配月交點，十二律配十二宮。黃鐘預設為 C = 256 Hz，也可定在十二個音的任何一個；律制可選三分損益、十二平均律、純律。十二律配十二宮按辰名對應（黃鐘 = 子 = 玄枵 = 寶瓶），另一種按日躔的算法見「凡例」。

七個分頁：分析（鍵盤與發聲）、和弦譜、六十四卦、太玄、十二律、凡例、彩蛋。彩蛋一頁把薩菲丁（Ṣafī al-Dīn al-Urmawī）十七律裡五個全音的 3⁵ = 243 種切法，排成《太玄》的二百四十三表。

律數、音分、各種計數都是算出來的，可以覆核；對應關係則是本頁自己定的，「凡例」和上文都分開標明。名字 musicomancy 由希臘文 μουσική 與 μαντεία 拼成，是為本頁起的，不是既有術語。本頁不占吉凶，只是借占書的符號來記樂。
