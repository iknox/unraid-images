# unraid-images

Wrapper Docker images that back the templates in [unraid-templates](https://github.com/iknox/unraid-templates).

| Subdirectory          | Image                                       | Purpose                                          |
|-----------------------|---------------------------------------------|--------------------------------------------------|
| `garage-env/`         | `ghcr.io/iknox/garage-env`                  | Env-var-configured wrapper around Garage v2.4.1  |
| `bonsai-prism-vulkan/`| `ghcr.io/iknox/bonsai-prism-vulkan`         | PrismML llama.cpp Vulkan server for Bonsai 2.5 27B (Strix Halo) |
| `clef-flash-llama/`   | `ghcr.io/iknox/clef-flash-llama`            | Cloudflare clef-flash decision model via llama.cpp /v1/systemone (Strix Halo ROCm) |

Each subdirectory has its own Dockerfile and README; CI builds and pushes each image to GHCR on changes to its respective subdir.

The local LLM templates (`qwen38-flash-next-gufo`, `deepseek-v4-flash-vulkan`) use kyuz0's published images directly and are not built here.
