# RSS 2027 Stage 1 — first draft

Upload the ZIP into Overleaf using New Project > Upload Project. Set main.tex as the main document and pdfLaTeX as compiler. The project uses the supplied IEEEtran conference template conventions and plainnat/natbib. The included main.bbl permits local compilation without BibTeX; Overleaf can regenerate it from references.bib.

The compiled preview has five content pages and one references page. Replace the anonymous paper-ID placeholder when available. Verify the Overleaf-generated page count and author anonymity before submission. No supplemental material is included.

## Author checks (not part of manuscript)
- Confirm checkpoint and simulator details against code and raw runs. The draft is based on the exported research documentation, not a rerun of experiments.
- PROCESS_LOG.md sections 1–4 and 6: setup, success/jitter definitions, promotion table, padding and geometry results. MODEL_MAP.md: padding and representation probes. BEST_HISTORY.md: promotion criteria and overrides. LEARNINGS.md: constant translation negative result. RESEARCH_DUMP.md Q3, Q6, Q8, Q9, Q11: negative tasks, physical transfer, selection caveats, ten edits excluding original checkpoint.
- Verify face-pair probe splits and exact implementation details before strengthening causal or generalization claims. Reserved-placement aggregates were examined repeatedly during development, so a fresh lockbox is needed.
- Physical trials are exploratory and frame-judged, not a formal benchmark. Verify all recorded episodes and planned sample sizes with coauthors.
- Check related work for newer direct VLA weight-editing papers; the citations here are a starting set, not an exhaustive novelty survey. Review full author lists and publication status in BibTeX.
- Proposed hypotheses and validation experiments are author-reviewable suggestions, not completed experiments. Confirm feasibility and scope with collaborators. No external repository or supplementary material is required for Stage 1 review.
- RSS rules: https://roboticsconference.org/information/author-faq/ and https://roboticsconference.org/information/reviewer-guidelines/ . Verify current requirements before submitting.
