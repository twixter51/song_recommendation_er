# STAGE 1

## Input/Output

- **Input** — MP3, WAV, FLAC, M4A
- **Output** — JSON with file metadata and extracted audio features, plus a waveform plot

## Candidate tools

- Python, FFmpeg, NumPy, SciPy, Matplotlib, Pytest
- Librosa for checking feature calculations

## Candidate databases and services

- **Acoustic similarity** — Cyanite
- **Recording identification** — ACRCloud, AudD, AcoustID with Chromaprint
- **Melody search** — Musipedia
- **Samples and covers** — WhoSampled, SecondHandSongs
- **Listening patterns** — Last.fm
- **Metadata** — Discogs, MusicBrainz
- **Test datasets** — FMA, GTZAN, MTG-Jamendo, Million Song Dataset (features and metadata only)

## Candidates for similarity comparisons

- **Melody** — pitch contours and note intervals
- **Rhythm** — BPM, beat strength, onset patterns
- **Harmony** — key, chroma, chord progressions
- **Timbre** — MFCCs, spectral centroid, contrast and rolloff
- **Energy** — changes in RMS energy over time
- **Audio embeddings** — Discogs-EffNet, CLAP, MERT, OpenL3, MusicNN

## Candidate comparison methods

- Cosine similarity
- Euclidean distance on standardized features
- Weighted feature scores
- Nearest-neighbor search with FAISS or pgvector
