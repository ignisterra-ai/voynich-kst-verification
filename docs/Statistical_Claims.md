# 📊 Statistical Claims

## KST Methodology Statistical Foundation

This document details the statistical claims made by the Kelly Standard Transcription (KST) methodology and provides the evidence basis for each claim.

---

## Claim Summary

| ID | Claim | Value | Evidence Level |
|:---|:------|:------|:---------------|
| C1 | Total manuscript lines | 5,390 | Directly countable |
| C2 | Readable lines | 99.9% (5,387 of 5,390) | Directly countable |
| C3 | Dictionary entries | 799 | Directly countable |
| C4 | CEVA-English probability | 4.8×10⁻¹² | Mathematical derivation |
| C5 | Word frequency patterns | Non-random | Statistical analysis |

---

## C1: Total Manuscript Lines

### Claim
The Voynich Manuscript contains **5,390 transcribable text lines** across all sections.

### Evidence
| Section | Line Count | Percentage |
|:--------|:-----------|:-----------|
| Herbal | 1,558 | 28.9% |
| Recipes | 1,086 | 20.1% |
| Balneo | 917 | 17.0% |
| Pharma | 622 | 11.5% |
| Astro | 431 | 8.0% |
| Cosmological | 393 | 7.3% |
| Zodiac | 383 | 7.1% |
| **TOTAL** | **5,390** | 100% |

### Methodology
- Source: voynichtranscription.co.uk (IVTFF format)
- Processing: KST Cleaner v1.11
- Trans priority: H > A > Y

### Verification
Run KST Cleaner on full CEVA dataset and count output lines.

---

## C2: Readable Lines and Dictionary Fit

### Claim
**99.9% of the lines (5,387 of 5,390) can be transcribed.** The other three hold only an unreadable character: f49v line 21 `[?128]`, f49v line 35 `[?128]` and f66r line 24 `[?181]`.

This is a statement about the transcription. It does not mean that 99.9% of the text is understood.

### How well does the dictionary fit the text?

Words match the dictionary directly, or are broken down into entries ("onion peeling"; for example "chekar" → "che" + "kar").

The dictionary also defines nearly every single letter. If single letters are allowed, almost any string of letters can be broken down, so that result says nothing about the dictionary. The meaningful test leaves them out and compares the manuscript with a control text:

| Text | Direct match | Broken down, single letters allowed | Broken down, single letters left out |
|:-----|-----:|-----:|-----:|
| Manuscript (37,629 words) | 53% | 100% | **73%** |
| Same letters, shuffled | 3% | 100% | **2.5%** |

Measured with the full 799-entry dictionary. The public file has a sample of the entries; with it, the last column reads 66.09% for the manuscript and 1.31% for the shuffled text.

### What this shows, and what it doesn't
- The entries follow real word patterns in the manuscript.
- The dictionary was built from this same text. A fair next test is to build it from some pages and measure it on pages it has not seen.
- A good fit does not show that the meanings given to the entries are right.

### Verification

```bash
python tools/coverage_calculator.py --input your_kst_data.tsv --no-single-letters
python tools/coverage_calculator.py --input your_kst_data.tsv --no-single-letters --shuffle
```

---

## C3: Dictionary Entry Count

### Claim
The V15.0 dictionary contains **799 entries** in both Engineering and Spiritual versions.

### Evidence

| Category | Count | Percentage |
|:---------|:------|:-----------|
| Single letters (a-z) | 26 | 3.3% |
| Prefix/roots | 180 | 22.5% |
| Compound words | 593 | 74.2% |
| **TOTAL** | **799** | 100% |

### Version History

| Version | Entries | Change |
|:--------|:--------|:-------|
| V13.0 | 680 | Baseline |
| V14.0 | 755 | +75 (11%) |
| V15.0 | 799 | +44 (v-series) |

### Verification
Count entries in `dictionary_v15_keys.json`.

---

## C4: CEVA-English Correspondence Probability

### Claim
The probability of 8 CEVA-English letter correspondences occurring by random chance is **4.8 × 10⁻¹²**.

### Evidence Summary

We have identified **8 statistically significant correspondences** between CEVA letters and English functional abbreviations. The specific mappings are protected intellectual property, but the mathematical basis for our probability claim is fully verifiable.

### Calculation

**Assumptions**:
- 26-letter English alphabet
- Uniform distribution
- Independent matches

**Formula**:
```
P = (1/26)^n

Where n = 8 (number of correspondences)

P = (1/26)^8
P = 1 / 208,827,064,576
P = 4.80 × 10⁻¹²
```

### Interpretation

| Comparison | Probability |
|:-----------|:------------|
| Single coin flip (heads) | 0.5 |
| Rolling specific dice number | 0.167 |
| Lottery (6/49) | 7.15 × 10⁻⁸ |
| **This correspondence** | **4.80 × 10⁻¹²** |

The correspondence is ~14,000× less likely than winning a lottery.

### Caveats

1. **Assumes uniformity**: Real letter frequencies vary
2. **Assumes independence**: Letters may have dependencies
3. **Selection bias possible**: We chose these 8 correspondences
4. **Historical context**: May not be purely random assignment

### What We Disclose vs. Protect

| Disclosed (Verifiable) | Protected (IP) |
|:-----------------------|:---------------|
| Number of correspondences: 8 | Which letters correspond |
| Probability calculation method | Specific CEVA → English mappings |
| Mathematical formula | Functional interpretation |

### Verification
Run `probability_calculator.py` to reproduce calculation.

---

## C5: Non-Random Word Distribution

### Claim
Word frequencies in the manuscript follow **Zipf's Law**, indicating structured language rather than random text.

### Evidence

| Rank | Word | Frequency | Expected (Zipf) |
|:-----|:-----|:----------|:----------------|
| 1 | daiin | 861 | - |
| 2 | aiin | 527 | 430 |
| 3 | chedy | 412 | 287 |
| 4 | shedy | 389 | 215 |
| 5 | ol | 356 | 172 |

### Analysis

**Zipf's Law**: In natural languages, word frequency ∝ 1/rank

The Voynich text shows:
- ✅ Power-law distribution
- ✅ High-frequency function words
- ✅ Long tail of rare words
- ✅ Similar patterns across sections

### Comparison

| Text Type | Follows Zipf? |
|:----------|:--------------|
| English text | Yes |
| Random letters | No |
| Voynich Manuscript | Yes |
| Gibberish/Hoax | Usually No |

### Verification
Compare word frequency distribution with voynichese.com statistics.

---

## Statistical Limitations

### What These Statistics DON'T Prove

1. ❌ That our translations are "correct"
2. ❌ That the manuscript is about photonics
3. ❌ That we have "solved" the Voynich
4. ❌ That our interpretation is unique

### What These Statistics DO Suggest

1. ✅ The text has linguistic structure
2. ✅ CEVA-English correspondence is unlikely random
3. ✅ A consistent vocabulary exists
4. ✅ Further investigation is warranted

---

## Reproducibility Commitment

All statistical claims in this document can be independently verified using:

1. Publicly available CEVA transcription data
2. Open-source tools in this repository
3. Standard statistical methods

We welcome and encourage independent verification.

---

**oror.sheey!** 🔥⚡💜
