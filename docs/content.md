## Abstract

<div class="tldr">
<strong>Fallgorithm</strong> plays NES Tetris at up to 20 or 30 taps per second. It starts moving each piece before it can use the preview of the next one. First it finds every landing spot it can reach in time. Then it looks a few pieces ahead and uses a small neural network to estimate how many points each choice could earn over the rest of the game.
</div>

Across 2,000 games at each speed, Fallgorithm averaged **118,546 more points at 30 Hz** and **48,795 more at 20 Hz** than BetaTetris’s highest published average at each speed. Most of the lead came after the game sped up at level 29. Only the 30 Hz agent met both parts of our goal. We wanted an average lead of at least 100,000 points, with the lower end of the 95% confidence interval above 50,000.

Two limits matter when reading these scores. The game clock paused while the agent calculated its moves. The 300 ms delay controlled when it could use the preview. Also, the two projects used different piece generators and slightly different input rules, so we cannot attribute the entire gap to the agents alone.

<div class="metric-strip">
  <div class="metric-card">
    <div class="metric-value">+118,546</div>
    <div class="metric-label">vs BetaTetris Normal/high at 30 Hz<br>(2,580,785 mean, 2,000 games)</div>
  </div>
  <div class="metric-card">
    <div class="metric-value">+48,795</div>
    <div class="metric-label">vs BetaTetris Normal/high at 20 Hz<br>(1,928,637 mean, 2,000 games)</div>
  </div>
  <div class="metric-card">
    <div class="metric-value">3 × 370 KB</div>
    <div class="metric-label">float32 value networks, CPU only<br>(~3 core-min a game at 20 Hz, ~5 at 30 Hz)</div>
  </div>
  <div class="metric-card">
    <div class="metric-value">43.6%</div>
    <div class="metric-label">of 30 Hz games reach the 430-line cap<br>(98.0% reach level 39)</div>
  </div>
</div>

## Motivation

A gap on the far left of the board is useful only if the next long piece can get there. At level 29, a piece falls one row every frame. At level 39, it falls two. A move that was easy a few levels earlier can become impossible.

We tested whether an agent could score more by checking exactly which moves it could make, then learning from its own search how much each resulting board was worth. BetaTetris learns to choose moves through reinforcement learning. StackRabbit uses hand-written rules to rate boards.

We used three main constraints.

- **Tap speed.** Two presses of the same kind must be at least three frames apart at 20 Hz or two frames apart at 30 Hz.
- **Reaction time.** The agent can change its plan based on the next piece only after 18 frames (about 300 ms).
- **Game length.** Games start at level 18 with NTSC timing. Gravity doubles at level 39 (330 lines). The game ends once the player clears at least 430 lines or the stack gets too high.

## Game Demo

Watch the last two replays to see why score and survival tell different stories. The earlier 30 Hz agent (`v39r`) cleared 432 lines. Its successor (`d3v18`) cleared 431 but scored **156,380 more points**. Before level 29 alone, it cleared four lines at once 51 times, compared with 41 for its predecessor. Each of those clears is called a Tetris.

Both games start from the same seed. The timing of each move affects which piece comes next, so the sequences soon diverge. All five replays use the original controller inputs on [Block Stack](https://github.com/HarmonChew/block-stack) at commit `4d46782`. Each finishes with the recorded score and state hash.

<div id="replay-root" class="replay"></div>

For live play, [Block Stack Arena](https://block-stack-web.harmonchew.dev/) includes a Live AI mode. You can change the tap speed, reaction time and search depth during a game.

## Method

<figure class="method-fig" id="fig-arch">
  <img src="static/images/architecture.svg" alt="Fallgorithm's search and value pipeline">
<figcaption><strong>Figure 1.</strong> The agent finds reachable moves, chooses one, then revisits that choice when the preview becomes available. It trains its networks on positions from its own games.</figcaption>
</figure>

### Finding reachable moves

The agent tries every legal combination of shifts and rotations one frame at a time. It tracks gravity and the delay before each button can be pressed again. This breadth-first search finds every reachable landing spot, including those that require sliding or rotating just before the piece locks. It also saves the exact button presses needed to get there.

In Experiments 010 and 011, the C++ version reproduced the Python version’s inputs and ran 133 times faster. Finding reachable moves is exact. Looking ahead is more expensive, so the agent explores only the most promising moves in depth.

### Expectimax under a 300 ms reaction

The agent compares moves by averaging their possible outcomes, giving more weight to pieces that are more likely to appear. This is called **expectimax**. It makes two decisions per piece.

- **Choose an initial move.** Before the preview is available, the agent considers which piece might come next. It looks two pieces ahead for the four most promising moves. From level 29, it looks three pieces ahead for the best two (026, 027, 035).
- **Reconsider after 18 frames.** Now the agent knows the next piece. Through level 28 it compares up to eight moves for the current piece with up to eight replies for the next piece. It looks one unknown piece further and changes course if a different move looks better.

Looking further ahead helped most early in development. At 30 Hz, deeper search alone added about 114,000 points per game in a preliminary test. Combined with a retrained early-game network, it added about 157,000 on the held-out games (041). Later attempts to search even further showed no clear gain (040, 046).

### Three value networks, one per line band

At the end of each search, the agent adds the points earned along that path to an estimate of future points. A different network makes that estimate at each stage of the game.

| Lines cleared | Levels | Network |
|---|---|---|
| 0–229 | 18–28 | V18 |
| 230–319 | 29–37 | V29 |
| 320 onward | 38 onward | V39′ |

Both agents share the last network. They need different early and middle networks because tap speed changes which boards are safe. Swapping the middle networks cost the 30 Hz agent about 149,000 points a game (041) and the 20 Hz agent about 241,000 (047).

Each network takes 231 inputs describing the board, speed, lines left, pieces since the last long piece and previous piece. Two hidden layers of 256 and 128 units produce one score estimate. Each network uses about 370 KB of 32-bit weights and runs on a CPU.

### Learning from search

The agent plays games and occasionally tries a different move. It then revisits boards from those games and looks two unknown pieces ahead. It blends estimates from successive boards into training targets (λ-returns), fits the network to those targets and repeats. This approach is a form of TreeStrap (023, 029–036).

The hardest part was keeping estimates consistent when switching networks. In Experiment 034, a board could appear to lose the value of nearly 14 Tetrises just by crossing the 320-line boundary. We learned to use one scoring scale throughout each round of training.

We screened candidates on 500 games, then compared promising ones against the current agent on 500 development games with matching seeds. A candidate needed an average gain of at least 15,000 points and a 95% interval entirely above zero. We reserved a separate set of 1,000 games from Experiment 012 to measure the records.

## Results

### Progression

<figure class="chart-fig" id="chart-progression">
  <figcaption><strong>Figure 2.</strong> Mean score of each record agent at its promotion, from the first agent measured under the benchmark limits (008, a hand evaluation at 0.41M) to the final records. 008–010 were measured on Experiment 008's 300 seeds and everything from 012 on Experiment 012's 1,000 held-out seeds. The dashed lines are BetaTetris v1.0.0's best setting (Normal/high) at each speed, on its own 5,001 seeds. Hover a point for its change and source file.</figcaption>
</figure>

At 30 Hz, the first agent averaged about 410,000 points. Faster search, tuned weights and simulated play raised that to 1.80 million. Learned board values and deeper search brought it to 2.13 million. Training separate networks for different stages of the game and looking further ahead from level 18 brought it to 2.57 million.

At 20 Hz, the existing 30 Hz agent averaged 1.49 million. Retraining just the middle network raised that to 1.71 million. Deeper search and further training brought it to 1.92 million.

### Comparison with BetaTetris

We used two sets of games for different questions. The 1,000 held-out games above track progress within Fallgorithm. For the external comparison, each final agent played a fresh set of **2,000 games** at its own speed (039, 041). We compared those averages with [BetaTetris v1.0.0’s published averages](https://github.com/HarmonChew/fallgorithm-research/blob/main/experiments/039-comparison-betatetris/reference/betatetris-18f.json) from 5,001 games per setting. The agents played separate games.

The intervals below describe uncertainty in the difference between average scores. For each of 10,000 trials, we resampled Fallgorithm’s games and drew a BetaTetris average using its reported mean and standard error. These intervals do not account for differences in game rules.

| Format | Agent | Mean | Lines | vs BetaTetris Normal/high | 95% interval |
|---|---|---:|---:|---:|---|
| 20 Hz | `v36` | **1,928,637** | 327.1 | **+48,795** (1,879,842) | +36,860..+60,725 |
| 30 Hz | `d3v18` | **2,580,785** | 413.2 | **+118,546** (2,462,239) | +103,835..+132,829 |

At both speeds, the agents that scored the most did well at surviving to level 39. At 20 Hz, 83.1% of Fallgorithm games reached that level, compared with 74.9% for BetaTetris Normal/high. BetaTetris’s more cautious Normal/low setting survived more often (89.7%) but averaged 118,245 fewer points than Fallgorithm.

At 30 Hz, 98.0% of Fallgorithm games reached level 39, compared with 94.5% for BetaTetris Normal/high. The share reaching the 430-line cap was 43.6% versus 39.7%.

On the separate 1,000 held-out games, the records were **1,915,044** at 20 Hz and **2,567,392** at 30 Hz.

<figure class="chart-fig" id="chart-bands">
  <figcaption><strong>Figure 3.</strong> Where the points are. Mean points per game scored in each level band, and the share of lines cleared as Tetrises, for each record agent against BetaTetris Normal/high at the same speed. BetaTetris's band split comes from replaying its 60,012 stored game histories (Experiment 039, <code>clear_mix.json</code>).</figcaption>
</figure>

At **20 Hz**, levels 29–38 accounted for 36,514 points of the 48,795-point lead. Fallgorithm survived longer and earned slightly more points per line. Neither agent lasted long once gravity doubled at level 39.

At **30 Hz**, the biggest gain came even later. Fallgorithm gained 28,585 points at levels 29–38 and **87,483 points from level 39 onward**. At that speed it still cleared 33.0% of its lines in groups of four, compared with 28.8% for BetaTetris.

<figure class="chart-fig" id="chart-percentiles">
  <figcaption><strong>Figure 4.</strong> Final scores at the 1st, 5th, 10th, 50th, 90th and 99th percentiles for each record agent against BetaTetris's three Normal settings. Toggle the format.</figcaption>
</figure>

The advantage also shows up in a typical game. At 30 Hz the median score was 2,634,140 for Fallgorithm and 2,533,200 for BetaTetris Normal/high. At 20 Hz the medians were 1,976,850 and 1,938,860. Fallgorithm also scored higher at the 1st percentile, which describes the worst one game in a hundred.

### Why development stopped

<figure class="chart-fig" id="chart-closed">
  <figcaption><strong>Figure 5.</strong> Experiments after the records, each measured against the standing record agent in points a game, with its 95% interval where one was reported. None met both requirements for promotion. The dashed line marks the 15,000-point threshold. The shaded band is roughly what a 500-game development screen can resolve (half-widths of about ±22k at 20 Hz and ±29k at 30 Hz). The projected effect (045) and off-scale losses (047, 056b) are marked.</figcaption>
</figure>

The last score record came on November 20, 2026. Further changes to search, training and network design failed to produce a reliable improvement. The [December review](https://github.com/HarmonChew/fallgorithm-research/blob/main/experiments/REPLAN-2026-12.md) estimated that the remaining low-cost ideas might add 8,000 to 25,000 points per game. In 500 games, ordinary variation could easily hide a gain that small. We stopped pursuing higher scores.

### Can it play in real time?

The benchmark lets the agent finish thinking before the game clock advances. Experiments [058](https://github.com/HarmonChew/fallgorithm-research/tree/main/experiments/058-real-time) and [059](https://github.com/HarmonChew/fallgorithm-research/tree/main/experiments/059-faster-browser-ai) asked what happens if the pieces keep falling.

At the original browser speed, every simulated game ended around the start of level 29. Faster calculations and eight threads brought scores close to the paused benchmark in a small simulation of 20 games per setting. The simulation used timings from a 32-core server. It cannot tell us how well a typical laptop will play in real time. These tests left both score records unchanged.

The [experiment records](https://github.com/HarmonChew/fallgorithm-research/tree/main/experiments) cover the project from 000 through 059.

## What Didn't Work

Four lessons from the unsuccessful experiments shaped the final agents.

<div class="finding-grid">
  <div class="finding-card"><strong>Test changes in actual games.</strong> In Experiment 036, a network passed every training check but lost about 215,000 points per game in its sixth round of training. We limited later training runs to two rounds and used game scores to decide which networks to keep.</div>
  <div class="finding-card"><strong>Check what a losing board is worth.</strong> A new network agreed with the reference moves 5.45 percentage points more often in offline tests. In play it lost 1.9 million points per game. It could assign a losing board a value of 647,000 points. Limiting its influence prevented the collapse but produced no clear gain (056b, 057).</div>
  <div class="finding-card"><strong>Separate luck from skill.</strong> Starting from the boards tested in Experiment 042, the order of future pieces explained about 98% of the variation in final scores. That made a single game’s outcome a poor training target. We used estimates from search instead.</div>
  <div class="finding-card"><strong>Count the cost of preparing for later levels.</strong> Building up the left column helped at level 39. Each extra row of height gained about 2,000 points later but cost at least 10,600 points earlier (038).</div>
</div>

We also set aside two ideas. Precomputing moves for clean boards would add search depth where earlier tests found little benefit. Deliberately timing inputs to influence the next piece fell outside the goal of playing under human-like limits.

## Where the rules differ

Experiment 039 checked the two games’ rules before the comparison. The games agree on scoring, starting level, gravity, level changes, tap spacing, preview delay and line cap. Neither agent uses soft drop. Three differences remain.

- **Piece order.** In Block Stack, the random number generator advances every frame. Moving sooner or later can change the pieces that follow. BetaTetris uses TetrisGYM v5, where the sequence is independent of play. Long pieces appear at similar rates, but we did not measure the effect on scores.
- **Late moves.** Fallgorithm tracks shifts and rotations separately and can slide or rotate a piece several times just before it lands. BetaTetris allows one late slide. This may favour Fallgorithm at high speeds. We did not measure the size of that advantage.
- **Top of the board.** Block Stack allows pieces to lock in hidden rows where BetaTetris ends the game. Block Stack also gives the first piece a short delay.

## Reproducibility

You can check the results from a fresh checkout. Download the [20 Hz scores](static/data/comparison-20hz.csv) and [30 Hz scores](static/data/comparison-30hz.csv) and average the `score` column in each. With Node.js and Python installed, run these commands from the repository root to verify the five recorded games and view the paper.

```sh
node docs/static/js/check-games.mjs
python3 -m http.server -d docs 8000
```

Open [localhost:8000](http://localhost:8000). The replay check compares scores, lines, frame counts and final state hashes. It checks the saved inputs independently of the agent that chose them.

To rerun the historical native checks, follow the [setup instructions](https://github.com/HarmonChew/fallgorithm-research#setup) with Block Stack at `4d46782`. Use a clean engine checkout. The checks rewrite their tracked JSON summaries.

```sh
git -C ../block-stack checkout 4d46782
.venv/bin/python scripts/build_native.py
# re-play stored held-out games input for input (each gate rewrites its committed JSON)
PYTHONPATH=src .venv/bin/python -m block_stack_ai.experiment039 gate --jobs 28      # 28 v36 + 28 v39r games
PYTHONPATH=src .venv/bin/python -m block_stack_ai.experiment041eval gate --jobs 28  # 28 v39r, d3v18's base
# The demo check above covers one held-out d3v18 game. The 041 gate checks v39r.
```

The [research archive](https://github.com/HarmonChew/fallgorithm-research) includes the data used to generate each figure. Run `python scripts/build_whitepaper_data.py` there to rebuild the charts, CSV files and replay collection. The script checks the recorded averages and the score gaps. Figure 5 uses values transcribed from the individual experiment reports.

```bibtex
@misc{chew2026fallgorithm,
  title  = {Fallgorithm: How an AI Plays NES Tetris Under Tap and Reaction Limits},
  author = {Chew, Harmon},
  year   = {2026},
  month  = {December},
  note   = {Technical whitepaper},
  url    = {https://fallgorithm.harmonchew.dev/}
}
```
