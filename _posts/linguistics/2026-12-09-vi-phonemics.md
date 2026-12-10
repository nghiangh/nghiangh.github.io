---
title: Phonology in Vietnamese
slug: phonemics
order: 10
topics: [linguistics]
lang: en
authors: [nghia-hieu-nguyen]
math: true
---

The Vietnamese forms *ma*, *má*, and *mạ* contain the same sequence of consonant and vowel categories, yet their tones distinguish their meanings. This example raises two questions. What makes a difference in pronunciation contrastive, and how are the contrasting units organized within a syllable?

## Phones, phonemes, and allophones

**Phonetics** studies how speech sounds are produced, transmitted, and perceived. **Phonology** studies how a language or variety organizes those sounds into patterns and contrasts. The distinction matters when two physically different sounds serve the same function in a language.

| Unit | Notation | What it represents |
|---|---|---|
| Phone | `[pʰ]` | A speech sound described at the phonetic level |
| Phoneme | `/p/` | An abstract segmental category that participates in lexical or grammatical contrasts |
| Allophone | `[pʰ]`, `[p]` | A phonetic realization of a phoneme in a given variety |
| Written form | `⟨p⟩` | An orthographic symbol or string |

### Finding a contrast

A **minimal pair** consists of two forms with different meanings that differ in one phonological element in the same position. In Vietnamese *ba* ‘three’ and *ma* ‘ghost’, the nucleus /aː/ and tone *ngang* stay constant, and /ɓ/ contrasts with /m/ in the onset. In *bán* ‘sell’ and *bắn* ‘shoot’, the same onset /ɓ/, coda /n/, and tone *sắc* frame the contrast between /aː/ and /ă/. A minimal pair gives evidence that the difference is contrastive. Other evidence includes the environments where the sounds occur and alternations within a morpheme.

### Identifying allophones

In English, /p/ is typically aspirated in *pin* [pʰɪn] and unaspirated after /s/ in *spin* [spɪn]. The presence of aspiration is predictable in these environments. This pattern motivates treating the two sounds as allophones of /p/ in this analysis. **Complementary distribution** means that two sounds occupy disjoint sets of environments. It supports an allophonic analysis when the sounds are phonetically related and their distribution can be explained by a plausible rule. A distinction can be allophonic in one language and contrastive in another.

## Syllable structure

A **syllable** organizes segments around a **nucleus**, typically a vowel. The **onset** precedes the nucleus, and the **coda** follows it. The nucleus and coda together form the **rhyme** (also written *rime*) in the basic model. An absent constituent is marked with ∅ below.

| Example | Onset | Nucleus | Coda | Shape |
|---|---|---|---|---|
| *see* /siː/ | /s/ | /iː/ | ∅ | CV |
| *at* /æt/ | ∅ | /æ/ | /t/ | VC |
| *cat* /kæt/ | /k/ | /æ/ | /t/ | CVC |

A syllable is **open** when its coda is empty and **closed** when it has a coda. The labels C and V represent consonant and vowel positions in these examples. Some languages also allow a syllabic consonant as the nucleus, as in one pronunciation of English *button* [ˈbʌt.n̩]. **Phonotactics** describes the restrictions on which sounds can occupy these positions and which combinations are permitted.

A **lexical tone** is a contrast associated with a tone-bearing unit such as the syllable or rhyme. Pitch is a major cue, and some tone distinctions also involve voice quality or duration. Tone can distinguish forms whose segmental composition is the same.

## The Vietnamese syllable (âm tiết)

In a two-level analysis, the Vietnamese syllable contains an **onset**, a **rhyme**, and a **tone**. Within the rhyme, the **medial glide** precedes the **nucleus**, and the **coda** follows it. The nucleus and tone are required. The onset, medial, and coda can be empty, marked here with ∅. Tone belongs to the syllable and is shown alongside the segmental structure.

<figure class="article-figure">
  <img src="{{ '/assets/vietnamese-syllable-structure.png' | relative_url }}" width="1720" height="640" alt="A bilingual tree showing the Vietnamese syllable branching into onset, rhyme, and tone. Rhyme branches into medial glide, nucleus, and coda. Dashed boxes mark the optional onset, medial glide, and coda." loading="lazy">
  <figcaption>The solid boxes show the required structure, including tone. The dashed boxes show positions that can be empty.</figcaption>
</figure>

| Component | Vietnamese term | Function |
|---|---|---|
| Onset | Âm đầu | Consonant at the start of the syllable when present |
| Medial glide | Âm đệm | Optional rounding glide /w/ before the nucleus |
| Nucleus | Âm chính | Vocalic core, which can be a monophthong or a diphthong |
| Coda | Âm cuối | Optional closing consonant or offglide |
| Tone | Thanh điệu | Lexical contrast realized through pitch and sometimes voice quality |

### Parse a syllable

Tone names appear in their own column. The IPA symbol /ː/ marks vowel length, and the transcription of *quanh* groups final ⟨nh⟩ under /ŋ/.

| Written syllable | Onset | Medial | Nucleus | Coda | Tone |
|---|---|---|---|---|---|
| *nhạc* | /ɲ/ | ∅ | /aː/ | /k/ | nặng |
| *khuya* | /x/ | /w/ | /iə/ | ∅ | ngang |
| *quanh* | /k/ | /w/ | /aː/ | /ŋ/ | ngang |
| *uyên* | ∅ | /w/ | /iə/ | /n/ | ngang |
| *ương* | ∅ | ∅ | /ɯə/ | /ŋ/ | ngang |
| *kho* | /x/ | ∅ | /ɔ/ | ∅ | ngang |
| *lúa* | /l/ | ∅ | /uə/ | ∅ | sắc |

In *khuya*, ⟨kh⟩ represents the onset /x/ and the written rhyme is ⟨uya⟩. Within that rhyme, ⟨u⟩ represents the medial /w/ and ⟨ya⟩ represents the single diphthongal nucleus /iə/. The coda is empty. The absence of a written tone mark identifies *ngang*. In *uyên ương*, both syllables lack a written consonant onset. The initial ⟨u⟩ in *uyên* is a medial, while ⟨ươ⟩ in *ương* spells the nucleus.

Vietnamese wordplay (*nói lái*) can make the rhyme boundary visible. In *bí mật* $$\rightarrow$$ *bật mí*, the onsets /ɓ/ and /m/ stay in place, while the rhymes ⟨i⟩ and ⟨ât⟩ trade places along with their respective tones, *sắc* and *nặng*.

## Spelling and phonemes in Vietnamese

Vietnamese uses a relatively **transparent orthography**. In chữ Quốc ngữ, the letters and diacritics generally give a reliable guide to a syllable's phonemes and lexical tone. To read the spelling, group letters that work together and use each group's position in the syllable. Many spelling choices follow regular patterns conditioned by neighboring letters or by the structure of the rhyme.

| Spelling pattern | Examples | What it encodes |
|---|---|---|
| Several letters represent one phoneme | *nhà*, *pha* | ⟨nh⟩ represents the onset /ɲ/ and ⟨ph⟩ represents /f/. |
| The following vowel letter determines the onset spelling | *ca*, *kem*; *ga*, *ghế*; *nga*, *nghe* | The pairs ⟨c, k⟩, ⟨g, gh⟩, and ⟨ng, ngh⟩ represent /k/, /ɣ/, and /ŋ/, respectively. In these pairs, ⟨k⟩, ⟨gh⟩, and ⟨ngh⟩ are used before ⟨e⟩, ⟨ê⟩, and ⟨i⟩. |
| A written sequence can span two syllable positions | *ca*, *qua* | Both have the onset /k/. In *qua*, ⟨q⟩ spells the onset and ⟨u⟩ spells the medial /w/. |
| The presence of a coda can determine the spelling of a diphthong | *mua*, *muôn* | Both have the nucleus /uə/. It is written ⟨ua⟩ in open *mua* and ⟨uô⟩ before /n/ in *muôn*. |
| Vowel marks and tone marks encode separate contrasts | *tan*, *tân*, *tấn* | The circumflex in ⟨â⟩ identifies a different nucleus from ⟨a⟩. The acute accent in *tấn* marks *sắc*. Both *tan* and *tân* have unmarked *ngang*. |

The same letter can play different roles across syllables. For example, ⟨u⟩ is a nucleus in *thu*, a medial in *qua*, and part of the nucleus spelling ⟨ua⟩ in *mua*. The inventory below therefore lists spellings by syllable position.

## The inventory by syllable position

### Onset consonants (âm đầu)

| IPA | Spelling | Example | Articulation |
|---|---|---|---|
| /m/ | ⟨m⟩ | *ma* | Bilabial nasal |
| /ɓ/ | ⟨b⟩ | *ba* | Bilabial implosive |
| /f/ | ⟨ph⟩ | *pha* | Voiceless labiodental fricative |
| /v/ | ⟨v⟩ | *va* | Voiced labiodental fricative |
| /t/ | ⟨t⟩ | *ta* | Unaspirated coronal stop |
| /tʰ/ | ⟨th⟩ | *tha* | Aspirated coronal stop |
| /ɗ/ | ⟨đ⟩ | *đa* | Coronal implosive |
| /n/ | ⟨n⟩ | *na* | Coronal nasal |
| /l/ | ⟨l⟩ | *la* | Voiced lateral approximant |
| /s/ | ⟨x⟩ | *xa* | Alveolar fricative |
| /ʂ/ | ⟨s⟩ | *sa* | Retroflex fricative |
| /z/, /ʑ/, or /ʝ/ | ⟨gi⟩ | *gia* | Fricative transcriptions |
| /ʝ/ | ⟨d⟩ | *da* | Palatal fricative transcription |
| /r/ | ⟨r⟩ | *ra* | Rhotic |
| /c/ | ⟨ch⟩ | *cha* | Palatal stop category, also transcribed [t͡ɕ] for an affricated pronunciation |
| /ʈ/ | ⟨tr⟩ | *tra* | Retroflex stop category, also transcribed [ʈ͡ʂ] for an affricated pronunciation |
| /ɲ/ | ⟨nh⟩ | *nha* | Palatal nasal |
| /k/ | ⟨c, k⟩ | *ca*, *kem* | Voiceless velar stop |
| /ŋ/ | ⟨ng, ngh⟩ | *nga*, *nghe* | Velar nasal |
| /ɣ/ | ⟨g, gh⟩ | *ga*, *ghe* | Voiced velar fricative |
| /x/ | ⟨kh⟩ | *kha* | Voiceless velar fricative |
| /h/ | ⟨h⟩ | *ha* | Voiceless glottal fricative |

In *ta* and *tha*, /t/ and /tʰ/ contrast in aspiration. In *ba* and *ma*, /ɓ/ and /m/ share a bilabial closure but differ in how air is released or routed.

### Medial glide (âm đệm)

| IPA or position | Spelling example | Analysis |
|---|---|---|
| /w/ written ⟨o⟩ | *hoa* | /h/ + medial /w/ + nucleus /aː/ |
| /w/ written ⟨u⟩ | *khuya* | /x/ + medial /w/ + nucleus /iə/ |
| /w/ in ⟨qu⟩ | *qua* | Onset /k/ + medial /w/ + nucleus /aː/ |
| ∅ | *ca* | /k/ followed directly by the nucleus /aː/ |

The medial /w/ introduces lip rounding before the nucleus. Compare *ca* and *qua*. Both have /k/, /aː/, an empty coda, and *ngang*, while *qua* has /w/ in the medial position. When /w/ follows the nucleus, as in *sao*, it fills the coda position as a rounded offglide.

### Vowel nucleus (âm chính)

The tables list three diphthong nuclei and twelve monophthong entries, including the marginal /ɔː/ written ⟨oo⟩. To compare tongue position and lip rounding, look at close front /i/, close back unrounded /ɯ/, and close back rounded /u/. The breve in /ă/ and /ɤ̆/ marks a short vowel in this transcription. In Vietnamese spelling the breve in ⟨ă⟩ is part of the vowel letter, so *bắn* can carry the separate acute accent for *sắc*.

| Monophthong | Spelling | Example |
|---|---|---|
| /i/ | ⟨i, y⟩ | *tin*, *ly* |
| /e/ | ⟨ê⟩ | *tên* |
| /ɛ/ | ⟨e⟩ | *kem* |
| /ɯ/ | ⟨ư⟩ | *tư* |
| /ɤ/ | ⟨ơ⟩ | *sơn* |
| /ɤ̆/ | ⟨â⟩ | *sân* |
| /aː/ | ⟨a⟩ | *bán* |
| /ă/ | ⟨ă⟩ | *bắn* |
| /u/ | ⟨u⟩ | *thu* |
| /o/ | ⟨ô⟩ | *tô* |
| /ɔ/ | ⟨o⟩ | *to* |
| /ɔː/ | ⟨oo⟩, marginal entry before ⟨ng⟩ or ⟨c⟩ | *xoong*, *moóc* |

| Diphthong nucleus | Spellings | Examples |
|---|---|---|
| /iə/ | ⟨iê, yê, ia, ya⟩ | *tiên*, *yên*, *chia*, *khuya* |
| /uə/ | ⟨uô, ua⟩ | *muốn*, *mua* |
| /ɯə/ | ⟨ươ, ưa⟩ | *mượn*, *mưa* |

Each diphthong fills a single nucleus position. Compare *mua* and *muốn*. Both use /uə/, written ⟨ua⟩ in the open syllable and ⟨uô⟩ when /n/ follows. The same comparison works for *mưa* and *mượn*, which share /ɯə/. In *sao*, the nucleus is /aː/ and the following /w/ fills the coda.

### Coda (âm cuối)

This table adopts an eight-category analysis for the closing consonants and offglides. The empty position is listed separately.

| Coda | Common spelling | Example | Type |
|---|---|---|---|
| /m/ | ⟨m⟩ | *tam* | Nasal |
| /n/ | ⟨n⟩ | *tan* | Nasal |
| /ŋ/ | ⟨ng, nh⟩ | *tang*, *quanh* | Nasal |
| /p/ | ⟨p⟩ | *táp* | Oral stop |
| /t/ | ⟨t⟩ | *tát* | Oral stop |
| /k/ | ⟨c, ch⟩ | *tác*, *sách* | Oral stop |
| /j/ | ⟨i, y⟩ | *tai*, *tay* | Front offglide |
| /w/ | ⟨o, u⟩ | *sao*, *sau* | Rounded offglide |
| ∅ | No coda letter | *ta* | Open syllable |

The table groups the codas into three nasal consonants, three oral stops, and two offglides. Where the preceding vowel predicts their realization, /ŋ/ and /k/ group surface forms such as palatal [ɲ] and [c] for ⟨nh⟩ and ⟨ch⟩, and labial–velar [k͡p] for some syllables ending in ⟨c⟩. In *mát*, /t/ represents the coda category and [t̚] represents an unreleased pronunciation. Compare *tam* and *tan*, which hold the onset, nucleus, and tone constant and isolate the contrast between /m/ and /n/ in the coda.

### Tone (thanh điệu)

The series below holds the onset and nucleus constant while changing the tone. The descriptions illustrate relative pitch movement and voice quality in syllables without an oral stop coda. A tone category can have different phonetic realizations.

| Tone category | Written mark | Example | Example meaning | Illustrative pronunciation |
|---|---|---|---|---|
| Ngang | None | *ma* | ghost | Relatively level pitch |
| Huyền | Grave accent | *mà* | but | Lower, falling pitch |
| Sắc | Acute accent | *má* | cheek | Rising pitch |
| Hỏi | Hook above | *mả* | grave | Pitch dips and can rise again |
| Ngã | Tilde | *mã* | code | Rising pitch, often with an interruption in voicing |
| Nặng | Dot below | *mạ* | rice seedling | Short, falling pitch, often with glottal constriction |

In the native pattern, syllables with oral stop codas take only the written tone categories *sắc* or *nặng*. Compare *má* and *mạ* with *mát* and *mạt*. The last two have a stop closure, which limits the time available for voicing and changes the phonetic realizations of these tones. This restriction connects the tone to the internal structure of the rhyme.

To put the pieces together, parse *khoét*. The onset is ⟨kh⟩ /x/ and the rhyme ⟨oét⟩ contains the medial /w/, nucleus /ɛ/, and coda /t/. The acute accent marks *sắc*, one of the two tone categories available with this coda.

## References

- Cao Xuân Hạo (1998). Tiếng Việt: Mấy vấn đề ngữ âm, ngữ pháp, ngữ nghĩa. Nhà Xuất bản Giáo dục. [Library record](https://lib.qnu.edu.vn/TraCuuTaiLieuTruyenThong2Xem.aspx?intItemID=3954)
- Hoàng Thị Châu (2002). Phương ngữ học tiếng Việt. NXB Đại học Quốc gia Hà Nội.
- VNU University of Social Sciences and Humanities. *Vietnamese phonetics by Professor Doan Thien Thuat*. [Read the overview](https://ussh.vnu.edu.vn/eng/news/tin-hoat-dong/ngu-am-tieng-viet-cua-gs-doan-thien-thuat-80.html)
- Tran, T. T. H., Vallée, N., & Granjon, L. (2019). Effects of word position on the acoustic realization of Vietnamese final consonants. *Phonetica*, 76(1), 1–30. [DOI 10.1159/000485103](https://doi.org/10.1159/000485103)
- Verdonschot, R. G., Phương, H. T. L., & Tamaoka, K. (2022). Phonological encoding in Vietnamese: An experimental investigation. *Quarterly Journal of Experimental Psychology*, 75(7), 1355–1366. [DOI 10.1177/17470218211053244](https://doi.org/10.1177/17470218211053244)
