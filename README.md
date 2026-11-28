# MiniCPM-OCR fallback test data

Six Simplified Chinese comic pages, 85 manually marked lines. The two configurations were run through `MangaTranslator._run_ocr` three times on an RTX 4090, using the upstream 48px checkpoint and MiniCPM-OCR-1.0 BF16 served by vLLM 0.34.0. The input images and references were fixed before inference. The code under test is [b4e1108](https://github.com/lottshin/manga-image-translator/commit/b4e1108547263fc3f211bdfbd38f01182e325a40).

- [lines.csv](lines.csv) gives the reference, both transcriptions and whether a fallback request was sent for each line. Empty 48px outputs on the five rejected boxes are scored against the reference.
- [requests.csv](requests.csv) records the actual requests across all three passes, with crop hashes and completion status. [summary.json](summary.json) contains the per-page timings and match counts.
- Each page in [challenge](challenge) has the source image and translation URLs, image dimensions, transcriptions and quadrilateral coordinates in its reference file. The pages were resized to 1200 × 1694 before recognition. Detection, translation and rendering were outside the test.
- [examples.png](examples.png) shows two exact recoveries and one of the three repeats of the same incorrect sound effect.

*Pepper & Carrot* story and art by David Revoy. Simplified Chinese translation by Ran Zhuang (episodes 6 and 12) and Jing Yan, proofread by Ran Zhuang (episode 7). The example image crops and labels the published artwork. [Episode 6](https://www.peppercarrot.com/cn/webcomic/ep06_The-Potion-Contest.html) · [Episode 7](https://www.peppercarrot.com/cn/webcomic/ep07_The-Wish.html) · [Episode 12](https://www.peppercarrot.com/cn/webcomic/ep12_Autumn-Clearout.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
