# The WB Original Image Is Right There — So Why Can't You Answer When Someone Asks?

**TL;DR** — The journal email arrives: *"Please provide the unprocessed original image for this Western blot."* Your first reaction: it's on the lab imager's computer. You find the folder — the images from six months ago are still there. But the follow-up questions stop you cold: Is this the original file? Which run was it from? What was changed, and by whom? **The image exists, but its provenance can't be reconstructed.** AI makes this worse, not because it breaks rules, but because generative processing happens in steps that no longer leave a textual trail — "the processing was compliant, but it can't be narrated." The fix isn't paperwork after the fact; it's making the record grow from the moment of acquisition. The record's cost is lowest the earlier you pay it.

*By the e-BLOT content team, 2026-10-13.*

## 1. What's missing at the moment of questioning is "provenance"

When an editor or reviewer asks for the original image, the intent is usually not suspicion. They want to see: between the final published figure and the original signal, is there a path that can actually be walked?

The trouble is that in most labs this path was never written down. It's scattered across: the instrument's acquisition folder, a personal external drive, one page in a lab notebook, a chat message saying "this brighter version looks better." Each item alone looks fine; together, they fail.

Some believe keeping the original file is enough. It isn't. The original answers "where did the picture come from" — it cannot answer "what happened to it afterwards," and the latter is what review asks about most.

Concretely, here's what's usually missing when the questioning starts:

| What they ask | What you don't have at hand |
|---|---|
| Is this the original file? | A filename and path identifying the original version |
| Which experiment was it? | The mapping between image and sample, batch, antibody |
| What was changed? | A written description of processing steps |
| Who did it? | A record of the processor and the time |

None of the four is hard. The hard part is that nobody asks you to write them down at the time. By the moment you need them, everything must be reconstructed from zero.

## 2. An original image exists — but the path still can't be walked

From finished membrane to published figure, a WB image passes through several steps: choosing the exposure, adjusting grayscale, cropping bands, assembling panels. Every step is compliant — and each step takes it further from what it was, adding one more thing to explain.

Traditional adjustments can mostly be described in operational language: overall brightness lift, edge cropping. Both humans and machines understand such descriptions.

Generative AI pushes this to another level. It can cross several operations at once — denoise, enhance, segment, colorize — and hand you a button and a better-looking image. What was changed, and to what degree, no longer has corresponding text on the screen.

Hence an awkward situation: **the processing was compliant, but it can't be narrated.** Compliant processing doesn't become wrong because of AI — the cost of describing it went up.

## 3. Why this matters especially for WB

WB figures are almost never published "as shot."

They must map one-to-one with grouping, replicate counts, and quantification; they need molecular-weight markers, layout, and assembly with other panels. These operations are fine in themselves — provided the original is retained, the changes can be stated, and the final presentation doesn't alter what the experimental information supports.

Saving is easy. The hard part is answering, three months later, one by one:

- Which electrophoresis run did this batch of signal come from? Which membrane? Which antibody lot?
- Where is the original file — was it overwritten or re-saved since?
- What device, what time, what exposure parameters at acquisition?
- What processing did the published figure undergo — and whose hands were involved?
- Were AI tools used? At which step? Are the inputs and outputs still around?

Long projects, multi-person collaboration, staff turnover — the answers scatter into lab notebooks, instrument computers, personal folders, and chat logs. AI didn't create this broken chain; it just made it visible for the first time.

## 4. Move the "proof" forward to the moment of acquisition

Rather than assembling materials under questioning, let the record grow from the start.

A principle worth remembering: **the earlier you pay for the record, the cheaper it is.** Saving one copy at acquisition costs almost nothing; reconstructing it afterwards costs multiples — and may not be reconstructable at all.

DataSeal is an acquisition-and-attestation system for research images. It handles three things: raw data is encrypted and attested at the moment of acquisition; the entire process leaves a traceable audit trail; and output has a separate verification channel.

Placed back into that chain, its position is clear: **it manages the starting point and the process — not the conclusion.** It doesn't declare anyone's image real or fake. What it does is give you a path to walk back — to the second the image was acquired — when review requires it.

The boundaries must be stated too. It cannot automatically identify AI-generated images, cannot by itself judge whether an image was improperly processed, and is not a compliance certification or an acceptance guarantee. It doesn't replace records of samples, transfer, antibodies, or replicate experiments, and it doesn't replace the professional judgment of journals, institutions, or the researchers themselves.

## 5. What does an answer that "passes" look like?

Under questioning, a passing answer is usually short but complete: where the original file is, which experiment acquired it, what processing was done, by whom, and which dataset the published version corresponds to.

By contrast, the answers most likely to trigger follow-up questions:

- *"It should be on the instrument computer"* — location uncertain;
- *"Just routine adjustments"* — actions unclear;
- *"The senior student processed it back then"* — that person has left;
- *"The original may have been overwritten"* — the source is gone.

All four share one trait: they describe a **state**; none gives a **path**. And review looks precisely for the path. What you need to prepare in advance is not a set of talking points — it's a record chain that can be walked at any time.

## Closing

Don't wait for submission materials, project handover, or a questioned figure before hunting for the original. Starting today, pick one WB figure you plan to publish and give yourself ten minutes: can you assemble its original file, acquisition parameters, experimental context, and processing record?

If you can't, the problem is usually not the experiment — it's that the evidence chain was never designed into the daily workflow. Adding it isn't extra self-justification overhead; it's confidence when you're asked.

## FAQ

**How long should original images be kept?**
No universal hard rule, but at minimum cover the traceability period after publication — the whole cycle in which the work might be reviewed. The safe practice is archiving by project or batch, recording storage locations, and not leaving files only on the instrument's local machine.

**Is keeping only the instrument-exported original file enough?**
No. The original must stay mapped to samples, groups, antibody lots, acquisition parameters, replicate counts, and the final figure. An original divorced from its experimental context loses most of its review value.

**Can DataSeal help with journal review?**
Not as a pass. It records and traces acquisition provenance and process — it can answer "where did this image come from, what records were left at acquisition." Whether it satisfies a specific journal's requirements still depends on that journal's rules and human review.

## References and sources

- Nikon Small World official competition rules, accessed 2026-10-09. "AI generated videos are not permitted and Sponsor holds the right to request the original video for verification." https://enter.nikonsmallworld.com/small-world-in-motion/rules/
- Nature Portfolio: Image integrity and standards, accessed 2026-10-09. https://www.nature.com/nature/editorial-policies/image-integrity
- U.S. Office of Research Integrity: Forensic Images Samples, accessed 2026-10-09. "Authentication of a scientific image requires access to the original data." https://ori.hhs.gov/samples
- e-BLOT launches "DataSeal" system, free to research users worldwide, Xinhuanet, 2026-07-21. https://www1.xinhuanet.com/health/20260721/1cf22cff3c644d49a6ebab94794146a1/c.html

*Scope note: this article is popular-science content on research-image record-keeping and data traceability. It does not replace the specific requirements of target journals, institutions, or regulators. DataSeal's actual functions and applicability are subject to e-BLOT's latest official materials and actual device configuration.*
