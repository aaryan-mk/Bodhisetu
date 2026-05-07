# Bodhisetu

**A multimodal multilingual cultural-heritage dataset from India**

Bodhisetu documents cultural and biodiversity knowledge that does not appear on the indexed web. It is produced by the [Smriti](#) platform: an offline-first, model-in-the-loop collection pipeline spanning entity discovery, structured documentation, field capture, automated quality assurance, and grounded enrichment.

> Only **1.8%** of entities sampled from Bodhisetu are fully documented across web, Wikipedia, and Maps; **36.5%** are absent from all three.

## Phase 1 release

| Metric | Value | Notes |
|---|---|---|
| Entities              | **7,078**  | Cultural & biodiversity items |
| Resources             | **30,302** | 22,652 images, 6,920 videos, 730 consents |
| Voice memos           | **4,713**  | Oral descriptions (15.6% of resources), Sarvam ASR |
| Languages / States    | **6 / 5**  | Maithili, Kannada, Assamese, Nepali, Bodo, Tamil |
| Domains               | **27**     | 154 subdomains |
| Collectors            | **55**     | Community fieldworkers |
| Total storage         | **~540 GB**| |

Images average 3.35 MB at 3202 × 2752 pixels; videos total 35.6 hours at 44.9 s mean duration; GPS is attached to 79.5% of media.

## Geographic and linguistic coverage (14 taluks)

| State | Language | Resources | % | Taluks |
|---|---|---:|---:|---|
| Assam        | Assamese | 11,316 | 37.3% | Dhemaji, Guwahati, Majuli, Lakhimpur |
| Karnataka    | Kannada  |  5,981 | 19.7% | Chamarajanagar, Badami |
| Bihar        | Maithili |  4,565 | 15.1% | Benipur, Ghanshyampur, Pandaul |
| West Bengal  | Nepali   |  3,517 | 11.6% | Gorubathan, Kalimpong |
| Assam        | Bodo     |  3,185 | 10.5% | Sidli, Kokrajhar |
| Tamil Nadu   | Tamil    |  1,738 |  5.7% | Thiruvarur |
| **Total**    | **6 languages** | **30,302** | **100%** | **14 taluks** |

Three language families are represented: Dravidian, Indo-Aryan, and Tibeto-Burman.

## Voice-memo modality

Voice memos are a modality absent from comparable cultural datasets. Transcripts average 569 characters, roughly **4.9× longer** than typed descriptions. Adoption varies by language: Assamese 47.6%, Kannada 15.2%, Nepali 11.2%, Bodo 5.6%, Maithili 0.2%, Tamil 0%. Voice transcripts carry 2× more distinct information types per sample; the largest gaps are procedural knowledge (+26.8 pp) and community/social context (+25.5 pp).

## Two release versions

Bodhisetu is released in two parallel versions, sharing the same media.

- **raw** — community annotations as collected, gated only by automated QA.
- **enriched** — model-curated records with standardised category labels and web-grounded fields; every model-generated field is labelled.

Both versions are available on HuggingFace and via the tar download below.

## Download

- **Full dataset (tar, ~459 GB):** https://objectstore.e2enetworks.net/indic-culture/releases/bodhisetu-v1.tar.gz
- **SHA-256:** https://objectstore.e2enetworks.net/indic-culture/releases/bodhisetu-v1.tar.gz.sha256
- **HuggingFace (sample only):** https://huggingface.co/datasets/51Hypers/Bodhisetu — stratified sample of the full dataset for quick browsing and programmatic access. For the complete dataset, use the tar above.
- **Croissant metadata (with RAI):** https://huggingface.co/datasets/51Hypers/Bodhisetu/resolve/main/croissant.json

## Quick start

```python
from datasets import load_dataset

# Enriched view (default)
ds = load_dataset("51Hypers/Bodhisetu", "enriched", split="train")

# Raw, community-as-collected view
ds_raw = load_dataset("51Hypers/Bodhisetu", "raw", split="train")

for row in ds.take(3):
    print(row["entity_uid"], row["name"], row["taluk"], row["media_path"])
```

Tar form:

```bash
curl -O https://objectstore.e2enetworks.net/indic-culture/releases/bodhisetu-v1.tar.gz
sha256sum -c <(curl -sS https://objectstore.e2enetworks.net/indic-culture/releases/bodhisetu-v1.tar.gz.sha256)
tar xzf bodhisetu-v1.tar.gz
```

## Privacy

- Faces in all images and video frames are automatically blurred before release (SCRFD dual-scale face detection with a feathered elliptical Gaussian mask; temporal tracking bridges short detector drop-outs in video).
- Voice memos are released as ASR transcripts only; raw audio is not released.
- EXIF metadata is stripped from all images.
- GPS coordinates are released openly since documented entities are predominantly public places and practices.
- Consent records (signed or thumb-printed, geolocated PDF) are stored for identifiable knowledge holders via the collection app.

The dataset is NOT intended for face recognition, speaker identification, biometric analysis, or demographic inference about the documented communities.

## License

Released under **CC BY 4.0** with a community take-down policy: records are withdrawn in the next phase release on request, with the reason logged in the changelog.

## Citation

```bibtex
@misc{bodhisetu2026,
  title  = {Bodhisetu: A Multimodal Multilingual Cultural-Heritage Dataset from India},
  year   = {2026},
  note   = {Available at https://huggingface.co/datasets/51Hypers/Bodhisetu},
}
```
