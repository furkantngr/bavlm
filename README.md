# S1-VLM flight logs (seeds 0-2)

S1 with-VLM arm, 14 missions x 3 seeds = 42 flights, flown with `iha-vlm-ucus` @ `04dcb09` (`main`),
`uv run python -m uavlm.xai.experiments fly --only S1-VLM --seeds 0 1 2 --workers 1`, model `gemma4:12b` on local Ollama.

- `s1_vlm_seed{0,1,2}.tar.gz`: one archive per seed, camera images excluded.
- `fly_vlm.log`: run output (42/42, no HATA).
- `makine.txt`: machine and Ollama version.

Merge (in iha-vlm-ucus): `for f in s1_vlm_seed*.tar.gz; do tar -xzf "$f" -C runs/deneyler; done`
