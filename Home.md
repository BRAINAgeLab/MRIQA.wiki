<html><head></head><body><h1>MRIQC Visual QA Guide (MP-RAGE T1w) — GitHub Wiki Export</h1>
<p><strong>Audience:</strong> New undergraduate RA<br>
<strong>Goal:</strong> Visually rate MP-RAGE T1-weighted scans and flag artifacts using the MRIQC HTML rating widget.</p>
<hr>
<h2>1) Open the reports</h2>
<p><strong>Path:</strong><br>
<code>/orange/jjtanner/imagingData/jjtanner/proact/derivatives/mriqc</code></p>
<p>Typical filenames: <code>sub-&lt;ID&gt;_T1w.html</code> (sometimes under <code>sub-&lt;ID&gt;/anat/</code>).<br>
Open each HTML in a modern browser (JavaScript enabled).</p>
<hr>
<h2>2) Use the MRIQC rating widget</h2>
<p>At the top of the report you’ll find:</p>
<ul>
<li>
<p><strong>Overall quality slider:</strong> <strong>Exclude</strong> | <strong>Poor</strong> | <strong>Acceptable</strong> | <strong>Excellent</strong></p>
</li>
<li>
<p><strong>Artifact toggles:</strong> check all that apply</p>
</li>
<li>
<p><strong>Comments box:</strong> free-text notes</p>
</li>
</ul>
<h3>Lab definitions (use these)</h3>
<ul>
<li>
<p><strong>Exclude</strong> — Non-diagnostic. Major motion/ghosting, wrap-around overlapping cortex, coil failure, or severe noise/bias that impairs GM/WM delineation.</p>
</li>
<li>
<p><strong>Poor</strong> — Diagnostic with caution. Artifacts likely bias morphometry (e.g., cortical thickness/volumes) or brain-age estimates.</p>
</li>
<li>
<p><strong>Acceptable</strong> — Minor artifacts unlikely to bias downstream metrics.</p>
</li>
<li>
<p><strong>Excellent</strong> — Clean GM/WM contrast, minimal noise, uniform intensity.</p>
</li>
</ul>
<h3>Save the rating</h3>
<p>Use the widget’s download/save button to export a <code>.json</code> with your selections.<br>
<strong>Rename</strong> it immediately to include subject/session (e.g., <code>sub-0123_ses-01_T1w_rating.json</code>) and store it alongside the HTML.</p>
<hr>
<h2>3) What to inspect in the report</h2>
<ul>
<li>
<p><strong>Mosaics (axial, coronal, sagittal):</strong> blur, ghosting along the <strong>phase-encode (PE)</strong> axis, wrap-around, coil drop-outs, intensity shading.</p>
</li>
<li>
<p><strong>Background panes:</strong> look for zipper lines or alias ghosts outside the head.</p>
</li>
<li>
<p><strong>IQMs (numbers):</strong> context only—your <strong>visual</strong> call governs the rating.</p>
</li>
</ul>
<hr>
<h2>4) Artifact checklist — plain-English descriptions + how to spot</h2>
<blockquote>
<p>Rule of thumb:<br>
• Ghosts/replicas typically propagate <strong>along the PE direction</strong>.<br>
• Motion → blur/duplicated edges.<br>
• Bias field → smooth, large-scale shading.<br>
• Zipper/RF noise → thin bright line(s) traversing the image/background.</p>
</blockquote>
<h3>Head motion artifacts</h3>
<p><strong>What:</strong> Subject moved during 3D acquisition → blur and/or ghost replicas along PE.<br>
<strong>Spot:</strong> Blurred cortical ribbon; duplicated skull/brain edges repeating in PE direction.<br>
<strong>Why it matters:</strong> Biases thickness/volume; can force <strong>Exclude</strong> if severe.<br>
<strong>See also:</strong> <a href="https://mriquestions.com/motion-artifacts.html">Motion artifacts — MRIQuestions</a></p>
<h3>Eye spillover through PE axis</h3>
<p><strong>What:</strong> Eyeball motion/pulsation leaks signal into the brain along PE.<br>
<strong>Spot:</strong> Bright/ghosted anterior artifacts aligned with PE; often mitigated by choosing LR PE, but still visible.<br>
<strong>Why:</strong> Can mimic or obscure frontal cortex.<br>
<strong>See also:</strong> <a href="https://mriquestions.com/which-direction-pe.html">Phase-encode choice &amp; eye ghosts — MRIQuestions</a></p>
<h3>Non-eye spillover through PE axis</h3>
<p><strong>What:</strong> Vessel/CSF pulsation ghosts in PE.<br>
<strong>Spot:</strong> Repeating, dim vessel-shaped replicas near arteries/CSF spaces.<br>
<strong>Why:</strong> Structured ghosts can corrupt segmentation.<br>
<strong>See also:</strong> <a href="https://mriquestions.com/flow-ghosts.html">Flow/pulsation artifacts — MRIQuestions</a></p>
<h3>Coil failure</h3>
<p><strong>What:</strong> Defective/decoupled receive coil element(s).<br>
<strong>Spot:</strong> Asymmetric intensity drop-outs, streaks/banding, or mottled SNR unrelated to smooth B1 bias.<br>
<strong>Why:</strong> Non-uniform signal → unreliable morphometrics → usually <strong>Exclude</strong>.<br>
<strong>See also:</strong> <a href="https://mriquestions.com/rf-coils-intro.html">Coil artifacts overview — MRIQuestions</a></p>
<h3>Global noise</h3>
<p><strong>What:</strong> Elevated random speckle throughout the volume (low SNR).<br>
<strong>Spot:</strong> Grainy texture across WM/GM and background.<br>
<strong>Why:</strong> Degrades tissue contrast; unstable segmentation.</p>
<h3>Local noise</h3>
<p><strong>What:</strong> Patchy regions of higher noise (often peripheral or near bad coil elements).<br>
<strong>Spot:</strong> One hemisphere/region clearly noisier than the rest.<br>
<strong>Why:</strong> Can bias <strong>hemispheric</strong> measures.</p>
<h3>EM interference / perturbation (“zipper”)</h3>
<p><strong>What:</strong> External RF leak or hardware line noise.<br>
<strong>Spot:</strong> One or more <strong>thin bright lines/bands</strong> cutting across slices (often seen in background panes).<br>
<strong>Why:</strong> Can traverse cortex; rate <strong>Poor</strong> or <strong>Exclude</strong> if extensive.<br>
<strong>See also:</strong> <a href="https://mriquestions.com/zipper-artifact.html">Zipper artifact — MRIQuestions</a></p>
<h3>Problematic FoV prescription / wrap-around</h3>
<p><strong>What:</strong> FoV too small → <strong>aliasing</strong> copies anatomy onto opposite side (“fold-over”).<br>
<strong>Spot:</strong> Scalp/face/neck folded onto the brain.<br>
<strong>Why:</strong> Overlaps cortex → segmentation failure → typically <strong>Exclude</strong> if overlapping brain.<br>
<strong>See also:</strong> <a href="https://radiopaedia.org/articles/aliasing-artifact-mri">Aliasing (wrap-around) — Radiopaedia</a></p>
<h3>Aliasing ghosts</h3>
<p><strong>What:</strong> Repeated, shifted copies of anatomy from under-sampling/instability (distinct from simple wrap-around).<br>
<strong>Spot:</strong> Dim, periodically spaced duplicates along PE, sometimes only in background.<br>
<strong>Why:</strong> Confounds tissue boundaries and priors.</p>
<h3>Other ghosts (e.g., RF spoiling)</h3>
<p><strong>What:</strong> Imperfect RF/gradient spoiling leaves residual transverse magnetization → coherent ghosts.<br>
<strong>Spot:</strong> Regular, low-contrast replicas not explained by motion; may appear in partitions.<br>
<strong>Why:</strong> Structured noise that can survive averaging.</p>
<h3>Intensity non-uniformity (B1 bias; “bias field”/shading)</h3>
<p><strong>What:</strong> Smooth intensity shading from RF/B1 and coil profiles (not anatomy).<br>
<strong>Spot:</strong> One side brighter/darker brain-wide; <strong>smooth</strong> gradient without sharp boundaries.<br>
<strong>Why:</strong> Varies GM/WM contrast across brain → segmentation bias; minor amounts are common, flag if <strong>strong</strong>.<br>
<strong>See also:</strong> <a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST">Bias field &amp; FAST — FSL Wiki</a></p>
<h3>Temporal B1 field non-uniformity variation</h3>
<p><strong>What:</strong> Time-varying B1/coil behavior across the 3D readout.<br>
<strong>Spot:</strong> Slice/partition-dependent intensity striping/banding not explained by motion.<br>
<strong>Why:</strong> Can mimic pathology and alter GM/WM intensities across the stack.</p>
<h3>Processing (denoising, defacing, resampling)</h3>
<ul>
<li>
<p><strong>Denoising:</strong><br>
<strong>Spot:</strong> “Cartoon-like” over-smooth texture or too-crisp edges; fine structure lost.<br>
<strong>Why:</strong> Alters intensity distributions → segmentation bias.</p>
</li>
<li>
<p><strong>Defacing:</strong><br>
<strong>Spot:</strong> Face/ears zeroed or replaced; sometimes incomplete.<br>
<strong>Why:</strong> Acceptable for privacy, but <strong>flag</strong> if it intrudes on brain or creates frontal artifacts.</p>
</li>
<li>
<p><strong>Resampling:</strong><br>
<strong>Spot:</strong> Stair-step/pixelation on oblique edges; ringing from poor interpolation.<br>
<strong>Why:</strong> Alters geometry; can bias surface placement.</p>
</li>
</ul>
<h3>Other uncategorized artifact(s)</h3>
<p>Use when the issue doesn’t fit above.<br>
<strong>Describe:</strong> what you see, where (orientation/region), severity (mild/moderate/severe), and any likely cause.</p>
<hr>
<h2>5) Fast, consistent overall ratings</h2>
<ol>
<li>
<p><strong>Scan for automatic Exclude (≤90 s):</strong><br>
Wrap-around onto cortex, <strong>coil failure</strong>, or <strong>severe motion</strong> → <strong>Exclude</strong>.</p>
</li>
<li>
<p><strong>Evaluate contrast &amp; noise (≤60 s):</strong><br>
Strong <strong>bias field</strong> or <strong>global noise</strong> degrading GM/WM separability → typically <strong>Poor</strong>.</p>
</li>
<li>
<p><strong>Check background panes (≤30 s):</strong><br>
<strong>Zipper</strong> or periodic ghosts → toggle and comment.</p>
</li>
</ol>
<p>If torn between <strong>Acceptable</strong> vs <strong>Poor</strong>, ask: <em>Could this plausibly bias cortical thickness or brain-age?</em> If yes → <strong>Poor</strong>; if no → <strong>Acceptable</strong>.</p>
<hr>
<h2>6) Commenting standards (what to type)</h2>
<p>Use short, structured notes:</p>
<pre><code>Severity – Artifact – Location/Axis – Evidence
</code></pre>
<p><strong>Examples</strong></p>
<ul>
<li>
<p><code>Moderate – motion ghosting – PE=L/R – duplicates across frontal lobes; cortical ribbon blurred.</code></p>
</li>
<li>
<p><code>Severe – wrap-around – posterior – scalp folds onto occipital cortex; exclude.</code></p>
</li>
<li>
<p><code>Mild – B1 bias – left&gt;right shading; GM/WM still separable (acceptable).</code></p>
</li>
</ul>
<hr>
<h2>7) Calibration &amp; reliability</h2>
<ul>
<li>
<p>Co-rate an initial set of <strong>5–10</strong> diverse cases to align thresholds for <strong>Exclude/Poor/Acceptable/Excellent</strong>.</p>
</li>
<li>
<p>Double-rate ~10% of cases periodically; compute agreement (e.g., Cohen’s κ).</p>
</li>
<li>
<p>Use the same definitions in this guide to keep ratings consistent.</p>
</li>
</ul>
<hr>
<h2>8) Quick reference (toggle → typical rating impact)</h2>

Artifact | Typical impact on overall rating
-- | --
Head motion | Often Poor; Exclude if severe blur/replicas through cortex
Eye spillover (PE) | Poor if into cortex; Acceptable if faint/anterior only
Non-eye spillover | Poor if widespread; else Acceptable
Coil failure | Usually Exclude
Global/Local noise | Poor if GM/WM separability compromised
EM interference (zipper) | Poor; Exclude if it crosses cortex extensively
FoV wrap-around | Exclude if overlapping brain; Poor if near brain
Aliasing ghosts | Poor if near cortex; Acceptable if faint/background
Other ghosts (RF spoiling) | Poor if structured and repeated
B1 bias (INU) | Poor if strong; else Acceptable
Temporal B1 variation | Poor if partition banding alters contrasts
Processing (denoise/deface/resample) | Flag and describe; rating depends on severity
Other | Describe clearly; judge by impact on segmentation/metrics


<hr>
<h2>9) Reference links (examples &amp; background)</h2>
<ul>
<li>
<p>MRIQC: <a href="https://mriqc.readthedocs.io/">User docs</a>, <a href="https://www.nipreps.org/mriqc/">NiPreps MRIQC</a></p>
</li>
<li>
<p>Motion artifacts: <a href="https://mriquestions.com/motion-artifacts.html">MRIQuestions — Motion</a></p>
</li>
<li>
<p>Phase-encode direction &amp; eye ghosts: <a href="https://mriquestions.com/which-direction-pe.html">MRIQuestions — PE direction</a></p>
</li>
<li>
<p>Flow/pulsation ghosts: <a href="https://mriquestions.com/flow-ghosts.html">MRIQuestions — Flow ghosts</a></p>
</li>
<li>
<p>Zipper artifact: <a href="https://mriquestions.com/zipper-artifact.html">MRIQuestions — Zipper</a></p>
</li>
<li>
<p>Wrap-around (aliasing): <a href="https://radiopaedia.org/articles/aliasing-artifact-mri">Radiopaedia — Aliasing artifact (MRI)</a></p>
</li>
<li>
<p>Bias field / INU: <a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST">FSL FAST (bias field)</a></p>
</li>
</ul>
<hr>
<h2>10) End-to-end checklist (per subject)</h2>
<ol>
<li>
<p>Open <strong>T1w HTML</strong> report.</p>
</li>
<li>
<p>Screen for <strong>Exclude</strong> triggers first (wrap-around onto brain, coil failure, severe motion).</p>
</li>
<li>
<p>Toggle <strong>all</strong> observed artifacts.</p>
</li>
<li>
<p>Assign the <strong>overall rating</strong> using the lab definitions.</p>
</li>
<li>
<p>Add a <strong>concise comment</strong> in the standard format.</p>
</li>
<li>
<p><strong>Download</strong> the rating <code>.json</code>, rename with subject/session, and store it next to the HTML.</p>
</li>
</ol></body></html># MRIQC Visual QA Guide (MP-RAGE T1w) — GitHub Wiki Export

**Audience:** New undergraduate RA
**Goal:** Visually rate MP-RAGE T1-weighted scans and flag artifacts using the MRIQC HTML rating widget.

---

## 1) Open the reports

**Path:**
`/orange/jjtanner/imagingData/jjtanner/proact/derivatives/mriqc`

Typical filenames: `sub-<ID>_T1w.html` (sometimes under `sub-<ID>/anat/`).
Open each HTML in a modern browser (JavaScript enabled).

---

## 2) Use the MRIQC rating widget

At the top of the report you’ll find:

* **Overall quality slider:** **Exclude** | **Poor** | **Acceptable** | **Excellent**
* **Artifact toggles:** check all that apply
* **Comments box:** free-text notes

### Lab definitions (use these)

* **Exclude** — Non-diagnostic. Major motion/ghosting, wrap-around overlapping cortex, coil failure, or severe noise/bias that impairs GM/WM delineation.
* **Poor** — Diagnostic with caution. Artifacts likely bias morphometry (e.g., cortical thickness/volumes) or brain-age estimates.
* **Acceptable** — Minor artifacts unlikely to bias downstream metrics.
* **Excellent** — Clean GM/WM contrast, minimal noise, uniform intensity.

### Save the rating

Use the widget’s download/save button to export a `.json` with your selections.
**Rename** it immediately to include subject/session (e.g., `sub-0123_ses-01_T1w_rating.json`) and store it alongside the HTML.

---

## 3) What to inspect in the report

* **Mosaics (axial, coronal, sagittal):** blur, ghosting along the **phase-encode (PE)** axis, wrap-around, coil drop-outs, intensity shading.
* **Background panes:** look for zipper lines or alias ghosts outside the head.
* **IQMs (numbers):** context only—your **visual** call governs the rating.

---

## 4) Artifact checklist — plain-English descriptions + how to spot

> Rule of thumb:
> • Ghosts/replicas typically propagate **along the PE direction**.
> • Motion → blur/duplicated edges.
> • Bias field → smooth, large-scale shading.
> • Zipper/RF noise → thin bright line(s) traversing the image/background.

### Head motion artifacts

**What:** Subject moved during 3D acquisition → blur and/or ghost replicas along PE.
**Spot:** Blurred cortical ribbon; duplicated skull/brain edges repeating in PE direction.
**Why it matters:** Biases thickness/volume; can force **Exclude** if severe.
**See also:** [[Motion artifacts — MRIQuestions](https://mriquestions.com/motion-artifacts.html)](https://mriquestions.com/motion-artifacts.html)

### Eye spillover through PE axis

**What:** Eyeball motion/pulsation leaks signal into the brain along PE.
**Spot:** Bright/ghosted anterior artifacts aligned with PE; often mitigated by choosing LR PE, but still visible.
**Why:** Can mimic or obscure frontal cortex.
**See also:** [[Phase-encode choice & eye ghosts — MRIQuestions](https://mriquestions.com/which-direction-pe.html)](https://mriquestions.com/which-direction-pe.html)

### Non-eye spillover through PE axis

**What:** Vessel/CSF pulsation ghosts in PE.
**Spot:** Repeating, dim vessel-shaped replicas near arteries/CSF spaces.
**Why:** Structured ghosts can corrupt segmentation.
**See also:** [[Flow/pulsation artifacts — MRIQuestions](https://mriquestions.com/flow-ghosts.html)](https://mriquestions.com/flow-ghosts.html)

### Coil failure

**What:** Defective/decoupled receive coil element(s).
**Spot:** Asymmetric intensity drop-outs, streaks/banding, or mottled SNR unrelated to smooth B1 bias.
**Why:** Non-uniform signal → unreliable morphometrics → usually **Exclude**.
**See also:** [[Coil artifacts overview — MRIQuestions](https://mriquestions.com/rf-coils-intro.html)](https://mriquestions.com/rf-coils-intro.html)

### Global noise

**What:** Elevated random speckle throughout the volume (low SNR).
**Spot:** Grainy texture across WM/GM and background.
**Why:** Degrades tissue contrast; unstable segmentation.

### Local noise

**What:** Patchy regions of higher noise (often peripheral or near bad coil elements).
**Spot:** One hemisphere/region clearly noisier than the rest.
**Why:** Can bias **hemispheric** measures.

### EM interference / perturbation (“zipper”)

**What:** External RF leak or hardware line noise.
**Spot:** One or more **thin bright lines/bands** cutting across slices (often seen in background panes).
**Why:** Can traverse cortex; rate **Poor** or **Exclude** if extensive.
**See also:** [[Zipper artifact — MRIQuestions](https://mriquestions.com/zipper-artifact.html)](https://mriquestions.com/zipper-artifact.html)

### Problematic FoV prescription / wrap-around

**What:** FoV too small → **aliasing** copies anatomy onto opposite side (“fold-over”).
**Spot:** Scalp/face/neck folded onto the brain.
**Why:** Overlaps cortex → segmentation failure → typically **Exclude** if overlapping brain.
**See also:** [[Aliasing (wrap-around) — Radiopaedia](https://radiopaedia.org/articles/aliasing-artifact-mri)](https://radiopaedia.org/articles/aliasing-artifact-mri)

### Aliasing ghosts

**What:** Repeated, shifted copies of anatomy from under-sampling/instability (distinct from simple wrap-around).
**Spot:** Dim, periodically spaced duplicates along PE, sometimes only in background.
**Why:** Confounds tissue boundaries and priors.

### Other ghosts (e.g., RF spoiling)

**What:** Imperfect RF/gradient spoiling leaves residual transverse magnetization → coherent ghosts.
**Spot:** Regular, low-contrast replicas not explained by motion; may appear in partitions.
**Why:** Structured noise that can survive averaging.

### Intensity non-uniformity (B1 bias; “bias field”/shading)

**What:** Smooth intensity shading from RF/B1 and coil profiles (not anatomy).
**Spot:** One side brighter/darker brain-wide; **smooth** gradient without sharp boundaries.
**Why:** Varies GM/WM contrast across brain → segmentation bias; minor amounts are common, flag if **strong**.
**See also:** [[Bias field & FAST — FSL Wiki](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST)](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST)

### Temporal B1 field non-uniformity variation

**What:** Time-varying B1/coil behavior across the 3D readout.
**Spot:** Slice/partition-dependent intensity striping/banding not explained by motion.
**Why:** Can mimic pathology and alter GM/WM intensities across the stack.

### Processing (denoising, defacing, resampling)

* **Denoising:**
  **Spot:** “Cartoon-like” over-smooth texture or too-crisp edges; fine structure lost.
  **Why:** Alters intensity distributions → segmentation bias.
* **Defacing:**
  **Spot:** Face/ears zeroed or replaced; sometimes incomplete.
  **Why:** Acceptable for privacy, but **flag** if it intrudes on brain or creates frontal artifacts.
* **Resampling:**
  **Spot:** Stair-step/pixelation on oblique edges; ringing from poor interpolation.
  **Why:** Alters geometry; can bias surface placement.

### Other uncategorized artifact(s)

Use when the issue doesn’t fit above.
**Describe:** what you see, where (orientation/region), severity (mild/moderate/severe), and any likely cause.

---

## 5) Fast, consistent overall ratings

1. **Scan for automatic Exclude (≤90 s):**
   Wrap-around onto cortex, **coil failure**, or **severe motion** → **Exclude**.
2. **Evaluate contrast & noise (≤60 s):**
   Strong **bias field** or **global noise** degrading GM/WM separability → typically **Poor**.
3. **Check background panes (≤30 s):**
   **Zipper** or periodic ghosts → toggle and comment.

If torn between **Acceptable** vs **Poor**, ask: *Could this plausibly bias cortical thickness or brain-age?* If yes → **Poor**; if no → **Acceptable**.

---

## 6) Commenting standards (what to type)

Use short, structured notes:

```
Severity – Artifact – Location/Axis – Evidence
```

**Examples**

* `Moderate – motion ghosting – PE=L/R – duplicates across frontal lobes; cortical ribbon blurred.`
* `Severe – wrap-around – posterior – scalp folds onto occipital cortex; exclude.`
* `Mild – B1 bias – left>right shading; GM/WM still separable (acceptable).`

---

## 7) Calibration & reliability

* Co-rate an initial set of **5–10** diverse cases to align thresholds for **Exclude/Poor/Acceptable/Excellent**.
* Double-rate \~10% of cases periodically; compute agreement (e.g., Cohen’s κ).
* Use the same definitions in this guide to keep ratings consistent.

---

## 8) Quick reference (toggle → typical rating impact)

| Artifact                             | Typical impact on overall rating                                   |
| ------------------------------------ | ------------------------------------------------------------------ |
| Head motion                          | Often **Poor**; **Exclude** if severe blur/replicas through cortex |
| Eye spillover (PE)                   | **Poor** if into cortex; **Acceptable** if faint/anterior only     |
| Non-eye spillover                    | **Poor** if widespread; else **Acceptable**                        |
| Coil failure                         | Usually **Exclude**                                                |
| Global/Local noise                   | **Poor** if GM/WM separability compromised                         |
| EM interference (zipper)             | **Poor**; **Exclude** if it crosses cortex extensively             |
| FoV wrap-around                      | **Exclude** if overlapping brain; **Poor** if near brain           |
| Aliasing ghosts                      | **Poor** if near cortex; **Acceptable** if faint/background        |
| Other ghosts (RF spoiling)           | **Poor** if structured and repeated                                |
| B1 bias (INU)                        | **Poor** if strong; else **Acceptable**                            |
| Temporal B1 variation                | **Poor** if partition banding alters contrasts                     |
| Processing (denoise/deface/resample) | **Flag** and describe; rating depends on severity                  |
| Other                                | Describe clearly; judge by impact on segmentation/metrics          |

---

## 9) Reference links (examples & background)

* MRIQC: [[User docs](https://mriqc.readthedocs.io/)](https://mriqc.readthedocs.io/), [[NiPreps MRIQC](https://www.nipreps.org/mriqc/)](https://www.nipreps.org/mriqc/)
* Motion artifacts: [[MRIQuestions — Motion](https://mriquestions.com/motion-artifacts.html)](https://mriquestions.com/motion-artifacts.html)
* Phase-encode direction & eye ghosts: [[MRIQuestions — PE direction](https://mriquestions.com/which-direction-pe.html)](https://mriquestions.com/which-direction-pe.html)
* Flow/pulsation ghosts: [[MRIQuestions — Flow ghosts](https://mriquestions.com/flow-ghosts.html)](https://mriquestions.com/flow-ghosts.html)
* Zipper artifact: [[MRIQuestions — Zipper](https://mriquestions.com/zipper-artifact.html)](https://mriquestions.com/zipper-artifact.html)
* Wrap-around (aliasing): [[Radiopaedia — Aliasing artifact (MRI)](https://radiopaedia.org/articles/aliasing-artifact-mri)](https://radiopaedia.org/articles/aliasing-artifact-mri)
* Bias field / INU: [[FSL FAST (bias field)](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST)](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FAST)

---

## 10) End-to-end checklist (per subject)

1. Open **T1w HTML** report.
2. Screen for **Exclude** triggers first (wrap-around onto brain, coil failure, severe motion).
3. Toggle **all** observed artifacts.
4. Assign the **overall rating** using the lab definitions.
5. Add a **concise comment** in the standard format.
6. **Download** the rating `.json`, rename with subject/session, and store it next to the HTML.