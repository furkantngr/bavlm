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
