# Bangla Lip Reading for Accessible Communication — Research Proposal

Dec 3, 2026 · @Frozen

## Problem and need

We propose the first accessible, privacy-first Bangla lip-reading system: a model that turns mouth movements into Bangla text for people who cannot rely on audio speech. About 9.6% of Bangladesh's population (roughly 13.7 million people) is deaf or hard of hearing ([Deafness in Bangladesh](https://www.wikipedia.org/wiki/Deafness_in_Bangladesh), from a 2013 national survey), and many more lose their voice after laryngectomy, stroke, intubation or dysarthria. Audio speech recognition fails all of them, and also fails in noisy wards, markets and buses. Bangla has over 250 million native speakers, yet no lip-reading tool works on real, unscripted Bangla video.

## Domain and gap

Visual speech recognition (VSR) reads speech from the mouth alone. In English it has matured on thousands of hours of video: open models such as Auto-AVSR, USR 2.0 and BRAVEn reach about 20–40% word error rate on real-world benchmarks. Bangla work has mostly been small word-level classification. The only open sentence-level model, BanglaLRS (WACV 2027), was trained on about 100 hours of broadcast news. No Bangla benchmark has human-verified, diverse test data, and none is designed for accessibility or medical use.

## Preliminary results (Nov 2026)

The current best Bangla model fails on new speakers, while the same pipeline works in English, so the gap is data and modelling, not tooling.

| Test | Result |
| --- | --- |
| English control: Auto-AVSR on a BBC podcast (116 clips) | 31% WER |
| BanglaLRS-Base on 84 verified clips from 4 new Bangla videos | 97.4% WER, 82.6% CER |
| Our fast mouth-crop pipeline vs standard crop | 59.4 vs 12.1 frames/s at equal accuracy (26.1% vs 26.9% WER) |
| Label check: our Bangla ASR (Whistle) vs human subtitles | 3–6% CER on good subtitles; caught a video with mistranslated subtitles |
| Pre-download screening from YouTube preview frames | Face rate within \~3 points of full processing; 50 videos (23.4 h) of usable Bangla talking-face video found in a 4-channel pilot |

## Objectives

1. **Benchmark:** a diverse, human-verified Bangla test set (news, talk shows, podcasts, lectures, several dialects, men and women, consented clinic-style recordings) with transcripts, word timestamps and face-quality metadata.
2. **Training corpus:** 300 hours of lips-only Bangla video with automatic, cross-checked labels.
3. **Model:** a Bangla lip-reading model that clearly beats the 97% WER baseline, plus an audio-visual variant for noisy settings.
4. **Evaluation:** a fair Bangla metric ladder (word, phonetic, character and viseme error) and a public baseline for a shared challenge.
5. **Accessibility pilot:** a silent-speech demo for people who cannot voice, tested with speech therapists or ENT clinicians.

## Method

1. **Find video cheaply:** list public Bangla channels, screen each video from its preview frames for a large single face, then check three short audio samples for Bangla speech before downloading. Every step is logged in one registry, so nothing is collected twice.
2. **Label:** transcribe with our Bangla ASR (Whistle, 23.8% WER on FLEURS), keep clips that agree with subtitles where these exist, and add word timestamps with forced alignment.
3. **Clean:** keep only clips where the visible lips move with the sound (lip-sync filter), which removes voice-overs and photo slides.
4. **Crop:** our fast mouth-crop pipeline (5× faster at equal accuracy) produces 96×96 lip videos.
5. **Verify the test set:** clips where ASR and subtitles agree are accepted automatically; humans check the rest, with a second annotator on 10–20% to report agreement.
6. **Model:** start from an English lip-reading encoder (Auto-AVSR), adapt it to Bangla, and compare a Bangla subword decoder, a Bangla language-model decoder and a two-stage lips → visemes → text model trained partly on text only. Report a scaling curve at 50, 100, 200 and 300 hours.

## Ethics, privacy and expected outcomes

This is accessibility technology, not surveillance or forensics. We collect only public speech by people in public roles plus consented recordings, exclude children, and train only on close-range, frontal video. We release mouth crops and lip landmarks only (no faces, names or public source links) under a research licence that bans surveillance, forensic and re-identification use, with an opt-out route. We will seek KUET ethics approval before large-scale collection, in line with Bangladesh's Personal Data Protection Ordinance 2025, which treats face images and voiceprints as sensitive data.

**Expected outcomes:** an open Bangla lip-reading benchmark and baseline, a 300-hour lips-only corpus, a peer-reviewed paper, a shared challenge, and a working silent-speech prototype for clinical feedback.
