# Adam Alhousiki

Stanford EE B.S./M.S. student working on GPU kernels, LLM inference systems, sparse linear algebra compilers, and hardware-software co-design. Previously an ASIC GPU Verification Intern on NVIDIA's SM team; currently doing research in Stanford's NCSys Lab and Accelerate Lab.

## Selected Work

- **[vllm-digital-twin](https://github.com/AdamAlhousiki/vllm-digital-twin)** - Discrete-event digital twin of the `vllm 0.22.0` V1 continuous-batching scheduler calibrated on Modal `A10G` and `2x H200` (`9.7%` A10G / `5.1%` H200 p99 TTFT error; isolated a `TP=2` CUDA-graph cap cliff and cut 32 req/s p99 from `0.824 s` to `0.370 s`).
- **[vpu8](https://github.com/AdamAlhousiki/vpu8)** - Programmable 8-bit SUBLEQ CPU and Wireworld GPU compiled into Raspberry Pi Zero H.264 silicon.
- **[fastest-histogram-cuda](https://github.com/foxboxxx/fastest-histogram-cuda)** - CUDA histogram kernel optimized `21x` on H100 (`6.59 ms` to `310 us`, `96.5%` L1 throughput, #1 on the Stanford CS149 leaderboard).
- **[cs229-stereo-temporal-filter](https://github.com/AdamAlhousiki/cs229-stereo-temporal-filter)** - Neural filtering for temporally consistent stereo depth in video.

## Links

- LinkedIn: https://www.linkedin.com/in/adamalhusaiki
- Email: adamco27@stanford.edu
