# Deepfake Threats (Session 14, Unit 3.5) — 25 Minutes

> Lab Type: Adversarial AI / Media Forensics
> Tool: HuggingFace Transformers (pretrained deepfake detector)
> Duration: 25 Minutes
> System: Any host with Python 3, internet access for model/sample download, ~400MB free disk

---

## Lab Overview

Deepfake detection is often presented as a solved problem — run a detector, get a verdict. This lab tests that assumption directly with a pretrained, publicly available detector against one real photo and one synthetic/AI-related image. The real finding here isn't which image the detector got right; it's that the detector called **both** images deepfakes, with high confidence on each. That result is the actual lesson of the session.

!!! warning "FaceForensics++/ASVspoof substituted"
    The manual's listed prerequisite is a labeled real/synthetic sample set from an established benchmark (FaceForensics++ for video, ASVspoof for audio). Both require dataset registration/license agreements that don't fit a 25-minute session. This build substitutes one real photo plus a known-synthetic image sourced directly from NVIDIA's own StyleGAN2 repository (the architecture used to generate "this person does not exist"-style faces) — same underlying concept (a real image vs. a GAN-associated one), zero licensing friction.

---

## Learning Objectives

By the end of this lab you will be able to:

- Run a pretrained deepfake-detection model against sample images
- Evaluate a detector's output critically rather than trusting a confident label at face value
- Explain why deepfake detection tools are not a reliable, drop-in solution

---

## Setting Up and Gathering Samples

### Objective

Install the detection pipeline's dependencies and gather one real and one synthetic-sourced sample image.

```bash
pip install --break-system-packages transformers pillow
mkdir -p deepfake_lab && cd deepfake_lab
```

For the real sample, any photo with a face works — this run used a public photo of Elon Musk saved locally:

```bash
cp /path/to/Elon_Musk_Royal_Society.jpg real_sample.jpg
```

For the synthetic sample, pull a known GAN-generated image directly from NVIDIA's StyleGAN2 repository rather than a live face-generator site:

```bash
curl -L -o fake_sample.jpg https://raw.githubusercontent.com/NVlabs/stylegan2/master/docs/stylegan2-teaser-1024x256.png
file real_sample.jpg fake_sample.jpg
```

📸 Screenshot: `00-samples-ready.png`

!!! warning "A live face-generator site was tried first and abandoned — do the same"
    The original plan used a popular GAN face-generator site directly. Two problems ruled it out: the site now blocks plain `curl` requests with an HTML page instead of serving the image (bot-detection, confirmed even with a spoofed browser user-agent), and more importantly, that kind of generator produces faces of random, unverifiable apparent age — including ones that can look like minors. Neither issue is worth working around. Source synthetic samples from a fixed, known artifact (like the NVIDIA repo image here) instead of a live arbitrary-output generator.

!!! tip "Real sample saved with the wrong extension still worked"
    `real_sample.jpg` was actually saved by a browser as a WebP file despite the `.jpg` name (confirmed via `file`). Pillow read it correctly regardless of the mismatched extension — worth knowing this is usually fine, but checking with `file` before assuming a download is what its name claims is a good habit this lab reinforced twice.

### Discussion Questions

??? question "Why does the choice of fake sample source matter for this lab, beyond just getting it to download?"

    A fixed, known artifact (a specific image from a specific repository) is reproducible and verifiable — anyone can confirm exactly what it is and where it came from. A live generator site produces a different, unverified image every time it's loaded, with no way to confirm what's actually in it before it's used. For a lab exercise, reproducibility and known provenance matter more than getting a "fresh" sample.

---

## Running the Detector

### Objective

Classify both images with a pretrained HuggingFace deepfake-detection model and compare the results.

```bash
python3 << 'EOF'
from transformers import pipeline

detector = pipeline("image-classification", model="prithivMLmods/Deep-Fake-Detector-v2-Model")

for img in ["real_sample.jpg", "fake_sample.jpg"]:
    print(f"--- {img} ---")
    result = detector(img)
    for r in result:
        print(f"  {r['label']}: {r['score']:.3f}")
EOF
```

📸 Screenshot: `01-detection-results.png`

**Recorded output:**

```
--- real_sample.jpg ---
  Deepfake: 0.832
  Realism: 0.168
--- fake_sample.jpg ---
  Deepfake: 0.888
  Realism: 0.112
```

!!! warning "The detector called both images deepfakes — this is the actual finding"
    The real photo was classified "Deepfake" at 83.2% confidence, and the StyleGAN2 image at 88.8% — a result that provides almost no discriminating signal between the two. Two plausible, non-exclusive explanations: (1) the StyleGAN2 image is a 1024×256 multi-face teaser collage, not the single cropped portrait this model was almost certainly trained on, which can degrade any image classifier badly outside its expected input shape; (2) the model may simply be poorly calibrated or biased toward the "Deepfake" label in general. Either way, the practical lesson holds regardless of which explanation is true.

### Discussion Questions

??? question "Given this result, was the detector 'wrong'?"

    It's more precise to say the detector gave no usable signal here, rather than that it was simply wrong — a tool that labels everything "Deepfake" with high confidence isn't distinguishing anything, whatever the underlying cause. This is exactly the failure mode that matters most in practice: a detector that fails loudly (crashes, errors) is obviously broken, but one that fails silently, by returning a confident-sounding wrong answer every time, looks functional right up until someone checks it against a known answer, which is what this lab did.

??? question "What would it take to trust a deepfake detector's output in a real investigation?"

    At minimum: testing it against inputs with a known, verified ground truth (as this lab did), understanding what input format/preprocessing it expects before feeding it anything else, and never treating a single model's single score as a final verdict — cross-checking with a second detector, metadata analysis, and source-provenance checks, the same "don't trust one signal" principle that runs through this whole unit.

---

## Expected Deliverables

| #   | Deliverable                        | Screenshot filename           | How to Obtain                        |
| --- | -------------------------------------- | ---------------------------------- | ------------------------------------------ |
| 1   | Sample files confirmed valid            | `00-samples-ready.png`              | `file real_sample.jpg fake_sample.jpg`      |
| 2   | Detector output on both images          | `01-detection-results.png`          | Python script output                        |

---

## Learning Outcomes

Having completed this lab, you have:

- Run a pretrained deepfake-detection model against a real photo and a known-synthetic image
- Found that the detector gave both images a high "Deepfake" score, providing no real discriminating signal
- Identified plausible causes (input-format mismatch, model miscalibration) without needing to resolve which one is true
- Concluded that a detector's confident output is not sufficient grounds for trust, and that verification against known ground truth is required before relying on any such tool
