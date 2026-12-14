# Reproduce the research results

## Inspect the evidence without training

Check the retained weights and run five games from recorded inputs with Node.js 24. Serve the paper locally and open [the demo](http://127.0.0.1:8000/#game-demo).

```sh
sha256sum -c SHA256SUMS
node docs/static/js/check-games.mjs
python3 -m http.server --bind 127.0.0.1 -d docs 8000
```

The five demo games check score, lines, frame count and final state hash. The score comparison uses the separate 2,000-game files for [20 Hz](docs/static/data/comparison-20hz.csv) and [30 Hz](docs/static/data/comparison-30hz.csv). The [retained inputs](experiments/release-evidence/README.md) include the per-game records, the older 30 Hz reference and the final held-out 30 Hz outcomes. The original 041 comparison table is retained [exactly as generated](experiments/041-30hz-deeper-search/table_goal.json), including the original temporary file names.

## Rebuild the figures

Use a full checkout and a separate engine clone next to this repository. These commands target Linux with Python 3.12, a C++20 compiler and CMake 3.20 or later. Use an empty directory for the clone.

```sh
git clone https://github.com/HarmonChew/block-stack.git ../block-stack
git -C ../block-stack checkout --detach 4d467820deb842bad3a1310b24fcfe9947f80292
python3.12 -m venv .venv
.venv/bin/python scripts/setup_engine.py
.venv/bin/python -m pip install -e '.[value]' pytest
.venv/bin/python scripts/build_native.py
.venv/bin/python scripts/build_whitepaper_data.py
git diff --exit-code -- docs/static/data
```

The figure builder uses tracked evidence only. It checks both averages and differences and regenerates the two CSVs, summary and replay collection. Figure 5 uses the values transcribed in the script and checks its source notes. For training, follow each experiment's recorded protocol, code revision and dependency versions. The final library includes later experiments. Older training guards intentionally check their original ABI and weights.

## Distinguish the agents

The 039 replay gate uses 28 stored v36 games and 28 predecessor v39r games. The 041 evaluation gate checks the same predecessor. Both commands rewrite historical outputs, so use a disposable checkout. The public release runner instead plays the first 28 games of each final agent in Experiment 012 order. It compares score, lines, level, termination and final state hash for both agents and the digest of the input stream for v36. d3v18's complete original inputs were not saved.

## Check the engine versions separately

Use the final engine for current tests. Historical identity tests for Experiments 004 and 005 require the earlier engine sources. The exact workspace here uses the renamed Python package in `../block-stack-legacy-8ca4158` and a native library built from that checkout. The directory name is a local convention. Preserve the earlier engine tree including the Python rename. For a new environment see the historical setup below.

```sh
export PYTHONPATH=src
.venv/bin/python -m pytest -q -m 'not integration' --ignore=tests/test_unit.py
.venv/bin/python -m pytest -q -m 'integration and not desktop' --ignore=tests/test_integration.py
BLOCK_STACK_ROOT=../block-stack-legacy-8ca4158 .venv/bin/python -m pytest -q tests/test_unit.py
```

In a checkout lacking Experiment 005's producer object, fetch it with `git fetch https://github.com/HarmonChew/fallgorithm-research.git refs/pull/20/head`. Do not rewrite the retained identities to fit a newer engine.

### Reconstruct the historical engine for 004 and 005

Use a fresh, separate clone. The old checkout combined the September engine with the package rename, including the associated documentation and preview. Experiment 004 fingerprints those files too. These commands reproduce the fingerprinted files without changing the current engine. Use GNU sed on Linux. An editable binding install also produces the package metadata text files covered by the fingerprint.

```sh
legacy=../block-stack-legacy-8ca4158
git clone -q https://github.com/HarmonChew/block-stack.git "$legacy"
git -C "$legacy" fetch origin 8ca4158711c2d6339cab1ee8d78aa65bd624c89d
git -C "$legacy" checkout --detach 8ca4158711c2d6339cab1ee8d78aa65bd624c89d
git -C "$legacy" diff 835dd8e e54cdbd -- python/ | git -C "$legacy" apply
(
  cd "$legacy"
  sed -i 's/^# project_name$/# Block Stack/;s/Desktop gameplay preview/Block Stack gameplay preview/;s/\[PROJECT_NAME\]/BLOCK STACK/g;s/project_name/block_stack/g;s/PROJECT_/BLOCK_STACK_/g' CMakeLists.txt README.md app/src/main.cpp docs/*.md tests/python/test_bindings.py tools/cli.cpp
  git show e54cdbd:docs/preview.png >docs/preview.png
)
.venv/bin/python -m venv .build/legacy-env
.build/legacy-env/bin/python -m pip install --no-deps -e "$legacy/python"
cmake -S "$legacy" -B .build/legacy-engine -DCMAKE_BUILD_TYPE=Release -DBLOCK_STACK_BUILD_APP=OFF -DBLOCK_STACK_BUILD_PYTHON=ON -DBLOCK_STACK_BUILD_TESTS=OFF
cmake --build .build/legacy-engine --target blocks_native --parallel 4
BLOCK_STACK_ROOT="$legacy" BLOCKS_NATIVE_LIB="$PWD/.build/legacy-engine/libblocks_native.so" PYTHONPATH="src:$legacy/python" .venv/bin/python -m pytest -q tests/test_unit.py tests/test_integration.py
```

The final engine changes three identity checks in `tests/test_integration.py`. Compare the retained evidence on this reconstructed checkout. Keep the final engine for the record agents.
