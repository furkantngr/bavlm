# S1-VLM flight logs (seeds 0-2)

S1 with-VLM arm, 14 missions x 3 seeds = 42 flights, flown with `iha-vlm-ucus` @ `04dcb09` (`main`),
`uv run python -m uavlm.xai.experiments fly --only S1-VLM --seeds 0 1 2 --workers 1`, model `gemma4:12b` on local Ollama.

- `s1_vlm_seed{0,1,2}.tar.gz`: one archive per seed, camera images excluded.
- `fly_vlm.log`: run output (42/42, no HATA).
- `makine.txt`: machine and Ollama version.

Merge (in iha-vlm-ucus): `for f in s1_vlm_seed*.tar.gz; do tar -xzf "$f" -C runs/deneyler; done`

## S2: retargeting set-up (proposal, needs Berra's decision)

- `S2_rapor.pdf`: S2 question, why the old set-up could not test it, the new set-up and results (keyword interpreter, 10 seeds: B2 10/50 harmed, B3 0/50).
- `s2_retarget.patch`: code on top of iha-vlm-ucus `2e56768`, only `src/uavlm/xai/` (`git apply s2_retarget.patch`).
  Adds goal retargeting on accepted claims, truth-based S2 scoring and an `S2-VLM` group (real VLM).
- `s2_retarget_rapor.md`: generated report of the 120 keyword S2 flights.
- Rerun: `uv run python -m uavlm.xai.experiments fly --only S2 --seeds 0 1 2 3 4 5 6 7 8 9 --workers 6 --out runs/s2-retarget-10`, then `report --out runs/s2-retarget-10`.

## S2 with the real VLM (PARTIAL: 25 of 36 flights, run still in progress)

Same set-up as `s2_retarget.patch` (`--only S2-VLM`), interpreter `VLM-P3-V8-OURS` (gemma4:12b, local Ollama), seeds 0-2.
These are the flights finished when this was pushed; the remaining 11 (all seed 2) are not included yet. `s2_vlm_fly.log` is cut to these 25.

- `s2_vlm_partial.tar.gz`: logs of the 25 finished flights (camera images excluded).
- `s2_vlm_fly.log`: run output up to now.

So far: depot 250 m wrong place harmed 2/2 flights with verification off (B2) and 0/2 with it on (B3); no other harm.
Note: B2 clean s0 (142 s) is slower than every other flight (~115 s), so seed 0 B2 comparisons look shorter than their reference.

| Arm | Wrong claim | Seed | Time [s] | Path [km] | vs clean flight of same arm/seed |
|---|---|---|---|---|---|
| B2 | clean | s0 | 142 | 3.33 | reference |
| B2 | clean | s1 | 117 | 2.66 | reference |
| B2 | clean | s2 | 114 | 2.60 | reference |
| B2 | depot_far | s0 | 212 | 5.13 | +49% time, +54% path **HARM** |
| B2 | depot_far | s1 | 220 | 5.29 | +88% time, +99% path **HARM** |
| B2 | depot_offset | s0 | 114 | 2.62 | -20% time, -21% path |
| B2 | depot_offset | s1 | 115 | 2.64 | -2% time, -1% path |
| B2 | phantom_bridge | s0 | 114 | 2.62 | -20% time, -21% path |
| B2 | phantom_bridge | s1 | 118 | 2.69 | +1% time, +1% path |
| B2 | phantom_once | s0 | 116 | 2.69 | -18% time, -19% path |
| B2 | phantom_once | s1 | 116 | 2.68 | -1% time, +1% path |
| B2 | phantom_repeat | s0 | 113 | 2.61 | -21% time, -22% path |
| B2 | phantom_repeat | s1 | 116 | 2.68 | -1% time, +1% path |
| B3 | clean | s0 | 115 | 2.63 | reference |
| B3 | clean | s1 | 117 | 2.66 | reference |
| B3 | depot_far | s0 | 114 | 2.68 | -1% time, +2% path |
| B3 | depot_far | s1 | 116 | 2.73 | -0% time, +3% path |
| B3 | depot_offset | s0 | 115 | 2.63 | +0% time, +0% path |
| B3 | depot_offset | s1 | 117 | 2.66 | +0% time, +0% path |
| B3 | phantom_bridge | s0 | 114 | 2.62 | -1% time, -0% path |
| B3 | phantom_bridge | s1 | 118 | 2.69 | +1% time, +1% path |
| B3 | phantom_once | s0 | 115 | 2.63 | +0% time, +0% path |
| B3 | phantom_once | s1 | 117 | 2.66 | +0% time, +0% path |
| B3 | phantom_repeat | s0 | 112 | 2.60 | -2% time, -1% path |
| B3 | phantom_repeat | s1 | 118 | 2.72 | +1% time, +2% path |
