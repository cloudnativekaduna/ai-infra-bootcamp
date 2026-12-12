<img width="1410" height="370" alt="image" src="https://github.com/user-attachments/assets/048cdcec-6bec-4e8b-b24f-33aad7b00912" />


# AI Infrastructure Bootcamp

An 8-week, hands-on bootcamp by **CNCF × CNCG Kaduna** for cloud engineers moving into AI infrastructure: running GPUs, serving models and keeping them fast in production.

Each week has one live 1-hour session with a guest tutor and a markdown walkthrough in this repo, so you can follow along live or work through it later at your own pace.

> The bootcamp runs every Saturday from 16 January to 6 March 2027. Session times are shared in the community channels.

## How to use this repo

1. Start with [Prerequisites](#prerequisites).
2. Each week lives in its own folder (`week-01/`, `week-02/`, …) with a `README.md` walkthrough.
3. Run the labs on the GPU environment shared with learners, or on your own hardware.
4. Stuck? Open an issue or ask in the community channel.

## Curriculum

Sessions run every Saturday from 16 January to 6 March 2027.

| Week | Date | Topic | Walkthrough |
|------|------|-------|-------------|
| 1 | Sat 16 Jan | GPU Hardware Basics and Serving Your First LLM | [week-01](./week-01) |
| 2 | Sat 23 Jan | Prefill, Decode and the GPU Memory Wall | [week-02](./week-02) |
| 3 | Sat 30 Jan | Inside the Serving Engine: KV Cache, PagedAttention and Continuous Batching | [week-03](./week-03) |
| 4 | Sat 6 Feb | Choosing a Serving Engine: vLLM vs SGLang, and where TensorRT-LLM fits | [week-04](./week-04) |
| 5 | Sat 13 Feb | Quantization and Speculative Decoding | [week-05](./week-05) |
| 6 | Sat 20 Feb | LLM Inference on Kubernetes: GPU Scheduling and Autoscaling | [week-06](./week-06) |
| 7 | Sat 27 Feb | Distributed Inference | [week-07](./week-07) |
| 8 | Sat 6 Mar | Production Inference Operations | [week-08](./week-08) |
 
## Prerequisites

- Comfortable with Linux and the command line
- Basic Docker and Kubernetes
- A GitHub account

## Recommended resources

- [AI Systems Performance Engineering](https://www.oreilly.com/library/view/ai-systems-performance/9798341627772/), Chris Fregly: the bootcamp's anchor book
- [100 Days of Inference](https://github.com/elizabetht/100-days-of-inference), Elizabeth T.: daily hands-on inference exercises
- [Inference Engineering](https://www.baseten.co/inference-engineering), Philip Kiely: a practical guide to serving models
- [GPU Performance Engineering Resources](https://github.com/wafer-ai/gpu-perf-engineering-resources), Wafer: a curated reading list from GPU fundamentals to production inference

## For tutors

Add your walkthrough as `week-XX/README.md`. It should be something learners can follow step by step without the live session: setup, commands, expected output and a short "what to try next". See the speaker guide for details.

## Contributing

Found a broken link, a typo or a better resource? Open an issue or a pull request.

## Organisers

CNCG Kaduna, organised by Rasheedat Atinuke Jamiu and Amina Lawal.

## License

MIT
