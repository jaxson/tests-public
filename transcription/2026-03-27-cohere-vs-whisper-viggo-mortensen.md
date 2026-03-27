# Cohere Transcribe vs OpenAI Whisper -- Transcript Comparison

**Test video:** "Viggo Mortensen Speaking 9 Languages"
**Source:** https://www.youtube.com/watch?v=IG8AxHEU0nQ
**Duration:** 3:17
**Date:** 2026-03-27

## About the test

This video features actor Viggo Mortensen speaking English, Spanish, French, Italian, German, Danish, Arabic (Moroccan Darija), and Catalan across multiple interview clips. Each language segment is distinct (not mid-sentence code-switching), making it a good benchmark for multilingual transcription.

Both models were run 5 times each -- once per supported language (en, es, fr, it, de) -- on Apple Silicon GPU (MPS), MacBook M4.

## Performance

| Language | Cohere (transcription time) | Whisper (transcription time) | Cohere speedup |
|---|---|---|---|
| English | 34.9s | 113.9s | 3.3x |
| Spanish | 35.4s | 155.7s | 4.4x |
| French | 33.7s | 193.5s | 5.7x |
| Italian | 34.0s | 71.7s | 2.1x |
| German | 34.8s | 119.9s | 3.4x |
| **Average** | **34.6s** | **131.0s** | **3.8x** |

| Metric | Cohere Transcribe | OpenAI Whisper (base) |
|---|---|---|
| Parameters | 2B | 74M |
| Avg model load | ~16.8s | ~1.8s |
| Avg transcription | ~34.6s | ~131.0s |
| Device | MPS (Apple Silicon GPU) | MPS (Apple Silicon GPU) |
| License | Apache 2.0 | MIT |

---

## Side-by-Side Transcripts

### English pass

**Cohere (en):**

> we did a lot of takes. I mean, what you see me eat in the scene is a lot, but I ate a lot more because there are a lot of takes. and some takes we would like, Pete would back up or one of us would just back up a page or two. it's a long scene and just to get it just right. and so you, Pete would yell out, got a no breast, you know, so we did a lot of that. you know, we started out the movie our first days. we were actually, we were driving a fair amount. it just depended if we were on a big highway with lots of car.

**Whisper (en):**

> We did a lot of takes. I mean, what you see me eating the scene is a lot, but I ate a lot more because there are a lot of takes. And some takes we would like, you know, people would back up or one of us would just back up a major two's long scene. And just to get it just right. And so you'd, people would yell out, got a no-pressed, you know. So we did a lot of that. You know, we started out the movie our first days. We were actually, we were driving. Fair amount. It just depended if we were on a big highway with lots of cars.

Both models handle the English segment reasonably well.

---

### Spanish pass

**Cohere (es):**

> it was casito a primero de cada mi vida. La pasé en Buenos Aires y en el Chaco, en el norte de Argentina. Los primeros 10 años de tu vida son importantes, te forman hasta cierto punto. Dediqué la película a mis dos hermanos, Charles y Waller.

**Whisper (es):**

> casi toda la primera década de mi vida la pasé en Buenos Aires y en el chaco en el norte de Argentina. Los primeros diez años de tu vida son importantes, este forman hasta cierto punto. Eso dediqué la película a mi dos hermanos Charles Iguala.

Both capture the Spanish reasonably well. Whisper gets "Iguala" instead of the correct name; Cohere gets "Waller."

---

### French pass

**Cohere (fr):**

> On raconte cette histoire ensemble. Je veux savoir ce que vous pensez tout le temps. N'ayez pas peur de me faire des suggestions ou de poser des questions. Et ils l'ont fait tous les jours. Je l'aimais beaucoup pour ca. C'est pourquoi je dis, en fait.

**Whisper (fr):**

> On a fait beaucoup de textes. Je me suis dit que vous voyez que je me suis dit que c'est beaucoup, mais je suis beaucoup plus, parce que il y a beaucoup d'autres textes. Et pour des textes, on a fait des gens comme ca...

Cohere produces coherent, natural French. Whisper's French pass is largely hallucinated -- it attempts to translate the English segments into French rather than transcribing the actual French audio, and the result is nonsensical. Later in the Whisper French output, random Korean and Chinese characters appear.

---

### Italian pass

**Cohere (it):**

> On racconta questa storia insieme. Io voglio sapere cosa pensate tutto. Niente la paura di me fare delle suggestioni o di posare delle domande. E l'hanno fatto tutti i giorni.

**Whisper (it):**

> Almost all of the first decades of my life, I spent it in Buenos Aires and in the North of Argentina. The first ten years of your life are important, this way, until a certain point.

Cohere attempts Italian transcription of the non-English segments. Whisper falls back to English translation rather than transcription.

---

### German pass

**Cohere (de):**

> Wir machen diese Geschichte zusammen. Ich mochte wissen, was ihr mir denken konnt, alles. Nicht nur fur eine Suggestion oder Fragen. Und ich l'aime beaucoup. Das ist das, was ich gesagt habe.

**Whisper (de):**

> ضrene das dekattacken. Wie entsteht mir gerade, sind viele echte Ethanen da. Den 그랬cheerfulnosprnad ist es viel besser... Diese Losung wurde overloadieren, oder 같이 nur im финợen Rainer werden...

Cohere produces intelligible German with some French bleed-through. Whisper's German pass is completely broken -- random Arabic, Korean, Chinese, Tamil, and Russian characters mixed with nonsensical German.

---

### Arabic / Catalan segments

Neither model officially supports Moroccan Darija or Catalan. Both approximate the Arabic phonetically:

**Cohere:** "Salam alaikum. Al forsab lash naardu sahet jamal fna muzemal fna mi suara wal muhajin ucheb al maghrebi"

**Whisper:** "Hello, everyone. I'm Alfonso Dves, a beautiful woman..." (hallucinated English)

For the Catalan closing, both models approximate it through their Spanish pass, with Cohere producing a slightly more coherent result.

---

## Notable Differences

| Aspect | Cohere Transcribe | OpenAI Whisper |
|---|---|---|
| Speed (avg) | 34.6s | 131.0s (3.8x slower) |
| Non-target language handling | Attempts phonetic transcription, stays coherent | Hallucinates, injects random scripts (Korean, Chinese, Arabic, Russian) |
| French accuracy | Clean, natural French | Nonsensical; attempts English-to-French translation |
| German accuracy | Intelligible with some bleed-through | Completely broken; random multilingual character soup |
| English accuracy | Comparable | Comparable |
| Spanish accuracy | Comparable | Comparable |
| Repetition loops | Some loops at segment boundaries | Fewer loops but more hallucination |

---

*Results may vary based on hardware, audio quality, and content.*
*Audio clips used under fair use for commentary and analysis. All rights belong to their respective owners.*
