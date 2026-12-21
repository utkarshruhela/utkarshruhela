# Hi, I’m Utkarsh Ruhela

I build tools for semiconductor procurement and AI infrastructure. My experiments focus on what it costs to get a usable result from an AI model.

My background is in applied mathematics and investing. I’m an MBA candidate at Duke Fuqua and a Senior Associate at Duke Capital Partners.

## Start here

- **[Semiconductor Sourcing](https://www.utkarshruhela.com/sourcing)** — Search 205 offerings from 174 suppliers, compare published specifications and draft a request for quotation that flags missing details.
- **[Local Inference Benchmark](https://www.utkarshruhela.com/benchmarking-local-inference)** — See where four small models succeeded or failed on 28 tasks, from extracting data to calling tools.
- **[Compute Finance](https://www.utkarshruhela.com/learn/compute-finance)** — Set a monthly budget, compare model providers and see which workflows you can afford to run.
- **[Laser-Melt Data Pipeline](https://www.utkarshruhela.com/ppde)** — My Python pipeline matched NIST X-ray frames to power readings. It accepted 100 of 451 frames and recorded why it rejected the other 351.
- **[Data Center Accelerator](https://www.utkarshruhela.com/datacenteraccelerator)** — Compare 18 infrastructure decisions and explore 72 potential partners across power, cooling and compute.

## When is a correct answer usable?

I ran four models on the same mini PC. Two tied on correct decisions, but the faster model often returned an answer the application couldn’t use directly.

| Model | Correct decisions | Met exact output requirements | Decode speed |
| --- | ---: | ---: | ---: |
| Qwen3-8B | 22/28 | 19/28 | 3.0 tokens/s |
| LFM2.5-8B-A1B | 22/28 | 7/28 | 16.5 tokens/s |

Liquid’s model decoded **5.5× as fast** as Qwen on this machine. For a workflow that calls tools, I’d also want to know how often a malformed response triggers a retry or lands on someone’s desk.

My [agent cost calculator](https://www.utkarshruhela.com/learn/agent-task-economics) lets you price those retries and human reviews per accepted task. For workloads you might run yourself, [Own or Rent GPUs?](https://www.utkarshruhela.com/learn/inference-tco) estimates the utilization needed to break even.

<details>
<summary><strong>Explore 13 more projects</strong></summary>

### Experiments and data pipelines

- **[GJOpen Forecasting Benchmark](https://www.utkarshruhela.com/gjopen-answer-evaluation)** — D1 scored 0.1674 and Jev 0.2064 on 1,005 resolved questions. Lower Brier scores are better. The models may have seen the outcomes during training.
- **[Ballot Guide Lab](https://www.utkarshruhela.com/votereducation)** — In our team’s historical California ballot guide pilot, the fine-tuned and untuned models each passed 2 of 15 strict AI-judged cases. Explore all 45 answers across three conditions.
- **[Physical Process Data Engine](https://www.utkarshruhela.com/physicalprocessdataengine)** — Follow a simulated rotor from raw video and sensor readings to labeled training examples. Inspect each change the agent made to the extraction settings.
- **[Local Transcription](https://www.utkarshruhela.com/transcription)** — Compare two Whisper models on the same 35-minute recording. Transcribing new audio requires a local Mac runner.

### Infrastructure and markets

- **[800 V DC](https://www.utkarshruhela.com/800vdc)** — Model how power conversion losses change the compute capacity available per megawatt.
- **[Explore Abundance](https://www.utkarshruhela.com/ai-infrastructure)** — Trace the inference stack from raw materials to a running model.
- **[Capital Markets Guide to AI](https://www.utkarshruhela.com/frontier-atlas)** — Explore 397 funding announcements from November 18 to December 17, 2026 by sector, company and investor.
- **[AI Infrastructure Dealflow](https://www.utkarshruhela.com/ai-dealflow)** — Trace financings and partnerships back to their original announcements.

### History and music

- **[HistoryFlow](https://history.utkarshruhela.com/)** — Explore historical events across time and geography.
- **[Indus Valley Glyphs](https://www.utkarshruhela.com/indus-explorer)** — Browse and compose signs from an undeciphered script.
- **[Adlib](https://www.utkarshruhela.com/adlib)** — Trim samples and build a rhythm in the browser.
- **[Guru Garu](https://www.utkarshruhela.com/gurugaru)** — Shape drum sounds and share a session.
- **[Remaster](https://www.utkarshruhela.com/remaster)** — Compare an audio track with a new master and export the result.

</details>

[Website](https://www.utkarshruhela.com/) · [Project archive](https://www.utkarshruhela.com/projects) · [Email](mailto:utkarsh.ruhela@duke.edu)
