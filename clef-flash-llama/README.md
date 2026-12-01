# clef-flash-llama

Cloudflare **clef-flash** (9B decision model, Apache 2.0) served by `llama-server` on AMD Strix Halo (`gfx1151`) via ROCm 10.0.

- **API:** `POST /v1/systemone` on `:8080` (System One / decision model contract, not chat completions)
- **Tester UI:** static [luongnv89/system1](https://github.com/luongnv89/system1) playground on `:8081` (MIT, vendored in `tester/`)
- **Default quant:** `Q4_K_M` from [bartowski/Cloudflare_clef-flash-GGUF](https://huggingface.co/bartowski/Cloudflare_clef-flash-GGUF) (~6.04 GB)

## Why

Clef-flash is a System One **decision** model: you send `state` + typed `questions` (`choice`, `score`, `noul`) and get probabilities back in one pass. It is a good fit for routing/classification (e.g. deciding which tool/agent should handle a request) where latency matters.

## Runtime config

`/app/start.sh` is baked in; the Unraid template seeds an editable copy to `/config/start.sh` on first boot. Edit `/config/start.sh` and restart to apply.

| Var | Default | Notes |
|---|---:|---|
| `MODEL_DIR` | `/models/Cloudflare_clef-flash-GGUF` | GGUF directory |
| `MODEL_FILE` | `Cloudflare_clef-flash-Q4_K_M.gguf` | Quant file; change with SHA/size below |
| `CTX` | `8192` | Context; decision prompts are usually short |
| `N_GPU_LAYERS` | `99` | Offload layers |
| `FLASH_ATTN` | `on` | Flash attention |
| `PORT` | `8080` | System One API |
| `TESTER_PORT` | `8081` | Static tester UI |
| `ALIAS` | `clef-flash` | Model name returned by server |
| `AUTO_DOWNLOAD` | `1` | Download GGUF if missing |
| `EXPECTED_SIZE` | `6040541344` | Must match `MODEL_FILE` |
| `EXPECTED_SHA256` | `cf747351...` | Must match `MODEL_FILE` (see start.sh) |
| `EXTRA_ARGS` | empty | Extra `llama-server` args |

## Swapping quants

To trade quality/latency, change `MODEL_FILE`, `EXPECTED_SIZE`, and `EXPECTED_SHA256` together. Bartowski Q4_K_M is the recommended default; IQ4_XS is smaller/faster with some quality risk (no imatrix available for decision models).

## Memory

Rough estimate for Q4_K_M with small context: ~7-9 GB steady state. Measure on-device with `docker stats` / Unraid dashboard.

## Devices (Strix Halo ROCm)

```bash
docker run --rm -it \
  --device /dev/dri --device /dev/kfd \
  --group-add video --group-add render \
  --security-opt seccomp=unconfined \
  --ulimit memlock=-1 --ipc=host \
  -p 8080:8080 -p 8081:8081 \
  -v /mnt/user/models:/models \
  -v /mnt/user/appdata/clef-flash-llama:/config \
  ghcr.io/iknox/clef-flash-llama:main
```

## Tester UI

The tester UI is vendored from [luongnv89/system1](https://github.com/luongnv89/system1) (MIT License, see `tester/LICENSE`). It is a static page; point it at `http://<host>:8080/v1` and send `/v1/systemone` requests.
