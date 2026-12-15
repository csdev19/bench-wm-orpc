# Benchmark replay repository

This repository is an isolated, throwaway replay used by an independent code-review benchmark.
It contains source trees copied from the upstream project below, exactly as they were
at the commits under review, with no later history:

- https://github.com/middleapi/orpc

Every upstream file keeps its original license (see the upstream `LICENSE`). All credit for the code belongs to
the upstream authors. Upstream CI workflows were removed; the only workflow here runs the review tool being measured.

Each `base/<id>` / `head/<id>` branch pair differs only by the upstream change under review.
