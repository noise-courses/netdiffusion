# Grading rubric — Assignment 2: NetDiffusion (synthetic traffic)

**10 points, graded for completion.** As with Assignment 1, if the notebook runs
and each question is answered in good faith, you get full credit. Quality of the
classifier in Part 3 is *not* graded.

| # | Item | Pts |
|---|---|---|
| **Part 1 — nPrint → image** | | **4** |
| Q1 | Describe in your own words how an nPrint CSV encodes a trace, and why a 2-D image can capture structure (local: within a packet; global: across packets) that a row-by-row CSV does not | 1 |
| Q2 | Your own nPrint-to-image conversion: code that reads the real nPrints, uses only the first 1024 packets, and writes images to `nd_data/student_converted_images/` | 2 |
| Q3 | Compare your method with NetDiffusion's `nprint_to_png.py`: advantages and disadvantages of each for a vision model | 1 |
| **Part 2 — image → nPrint** | | **3** |
| Q4 | Visual comparison of real vs. generated images; what looks problematic for converting back | 1 |
| Q5 | Your proposed reverse-conversion method and how it addresses the Q4 problems | 1 |
| Q6 | Run the provided post-processing scripts (`color_processor.py`, `image_to_nprint.py`) and compare their approach with yours: pros, cons, assumptions | 1 |
| **Part 3 — downstream classification** | | **3** |
| Q7a | Pipeline that uses only the first 3 packets of each nPrint as features (the provided loader does this) and trains/tests across real and generated data | 2 |
| Q7b | Reports performance (accuracy, and ideally a confusion matrix or per-class report) with a sentence on what it says about the synthetic data | 1 |

## Requirements that gate the score

- **The notebook must run.** Submit it *executed* (outputs saved). Error tracebacks
  in the cells that implement graded items, or no outputs at all, count as not
  running: those items earn 0 until fixed and resubmitted.
- **Descriptive answers are answers.** Q1, Q3, Q4, Q5, Q6 are prose; a few
  sentences each is plenty, but the markdown cell must not be empty.
- **Direction of the Part 3 experiment.** The assignment text says both "train on
  synthetic, test on real" and "train on real, test on generated". Either direction
  earns full credit; doing both is a nice touch, not required.
- **Data.** The `nd_data/` folder is downloaded from the Drive link in Q1; you do
  not need to commit it (images and nPrints are large). Committing it is harmless.
- **AI use.** Encouraged; acknowledge it in the notebook and be ready to explain
  your code.

## Late policy

Due 11:59 p.m. Chicago time on the due date; 96-hour grace balance for the term,
then half credit within one week, then zero. See the syllabus.
