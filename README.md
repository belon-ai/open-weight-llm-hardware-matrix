# Open-Weight LLM Hardware Matrix (On-Premise EU Edition)

Verified hardware sizing matrix mapping **43 open-weight AI models** (weights in GB by precision, developer, country, licence) to **32 GPU server models** across four NVIDIA GPU reference architectures.

Maintained by [belon.ai](https://belon.ai/en/) (on-premise AI platform and GPU infrastructure for European organisations). Full interactive catalogue and methodology: [Open-weight models we deploy on premises](https://belon.ai/en/platform/models/) and [Reference architectures](https://belon.ai/en/reference-architectures/).

## Machine-Readable Datasets

- [`data/models.csv`](data/models.csv) / [`data/models.json`](data/models.json) - open-weight models, precision weights, licences, and validated GPU configurations.
- [`data/servers.csv`](data/servers.csv) / [`data/servers.json`](data/servers.json) - GPU server chassis (GIGABYTE, MSI, Supermicro, ASUS, Compal), rack size, and supported configurations.

## Configuration Legend

| Config IDs | Architecture | GPU Hardware |
| --- | --- | --- |
| `D2 / D4 / D8` | Reference architecture D | 2, 4, or 8 x NVIDIA RTX PRO 4500 Blackwell Server Edition (32 GB GDDR7 each; 64-256 GB) |
| `C2 / C4 / C8` | Reference architecture C | 2, 4, or 8 x NVIDIA RTX PRO 6000 Blackwell Server Edition (96 GB GDDR7 each; 192-768 GB) |
| `B1 / B2 / B4 / B8` | Reference architecture B | 1, 2, 4, or 8 x NVIDIA H200 NVL with NVLink bridges (141 GB HBM3e each; 141-1,128 GB) |
| `A1 - A10` | Reference architecture A | 1 to 10 NVIDIA HGX B300 nodes, 8 x B300 GPUs/node with NVLink 5 (270 GB HBM3e each; 2.16-21.6 TB) |

## Open-Weight Models (43 Models)

| Model | Developer | Country | Licence | Tasks | Weights | Validated Configs |
| --- | --- | --- | --- | --- | --- | --- |
| ALIA-40b | Barcelona Supercomputing Center | ES | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 80.87 GB | D4 (BF16), D8 (BF16), C2 (BF16), B1 (BF16) |
| Apertus 1.5 70B | Swiss AI Initiative | CH | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 144.6 GB, FP8: 76.2 GB, NVFP4: 51.5 GB | C2 (NVFP4), B1 (FP8) |
| Bielik-11B-v3.2 | SpeakLeash | PL | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 22.34 GB, FP8: 11.44 GB, NVFP4: 6.66 GB | D2 (FP8), D4 (FP8), D8 (FP8), C2 (BF16), B1 (BF16) |
| Cohere Transcribe | Cohere | CA | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | speech | BF16: 4.13 GB | D2 (BF16), D4 (BF16), D8 (BF16) |
| DeepSeek-V4-Flash | DeepSeek | CN | [MIT](https://opensource.org/license/mit) | text, code | FP4+FP8: 166.9 GB, NVFP4: 175.6 GB | D8 (FP4+FP8), C2 (FP4+FP8), C8 (FP4+FP8), B2 (FP4+FP8), B8 (FP4+FP8), A1 (FP4+FP8), A2 (FP4+FP8), A4 (FP4+FP8), A8 (FP4+FP8), A10 (FP4+FP8) |
| DeepSeek-V4-Pro | DeepSeek | CN | [MIT](https://opensource.org/license/mit) | text, code | FP4+FP8: 892.7 GB, NVFP4: 941.1 GB | B8 (FP4+FP8), A1 (FP4+FP8), A2 (FP4+FP8), A4 (FP4+FP8), A8 (FP4+FP8), A10 (FP4+FP8) |
| DeepSeek-V4.1-Flash | DeepSeek | CN | [MIT](https://opensource.org/license/mit) | text, code | FP4+FP8: 510.3 GB, NVFP4: 428.99 GB | C8 (FP4+FP8), B8 (FP4+FP8), A1 (FP4+FP8), A2 (FP4+FP8), A4 (FP4+FP8), A8 (FP4+FP8), A10 (FP4+FP8) |
| Devstral 2 | Mistral AI | FR | [Modified MIT](https://huggingface.co/mistralai/Devstral-2-123B-Instruct-2512/blob/main/LICENSE) | code | FP8: 128.25 GB | C2 (FP8), C4 (FP8), C8 (FP8), B2 (FP8), B4 (FP8), B8 (FP8) |
| Devstral Small 2 | Mistral AI | FR | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | code | FP8: 25.79 GB | D2 (FP8), D4 (FP8), D8 (FP8), C2 (FP8) |
| EuroLLM-22B | EuroLLM consortium | PT | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 45.27 GB | D4 (BF16), D8 (BF16), C2 (BF16), B1 (BF16) |
| Gemma 4 26B-A4B | Google DeepMind | US | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 51.6 GB, FP8: 28.6 GB, NVFP4: 18.8 GB | D2 (NVFP4), D4 (NVFP4), D8 (NVFP4) |
| Gemma 4 31B | Google DeepMind | US | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 62.6 GB, FP8: 33.3 GB, NVFP4: 23.3 GB | D2 (NVFP4), D4 (NVFP4), D8 (NVFP4), B1 (FP8) |
| GLM-5.3 | Z.ai | CN | [GLM-5.3 License](https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE) | text, code | BF16: 1506.7 GB, FP8: 755.6 GB, NVFP4: 464.1 GB | C8 (NVFP4), B4 (NVFP4), B8 (FP8), A1 (FP8), A2 (FP8), A4 (FP8), A8 (FP8), A10 (FP8) |
| GLM-5.3-Flash | Z.ai | CN | [MIT](https://opensource.org/license/mit) | text, code | BF16: 642.7 GB, FP8: 328.3 GB, NVFP4: 204.4 GB | B4 (FP8) |
| gpt-oss-120b | OpenAI | US | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text, code | MXFP4: 65.25 GB | D4 (MXFP4), D8 (MXFP4), C2 (MXFP4), C4 (MXFP4), C8 (MXFP4), B1 (MXFP4) |
| gpt-oss-20b | OpenAI | US | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text, code | MXFP4: 13.76 GB | D2 (MXFP4), D4 (MXFP4), D8 (MXFP4) |
| Granite 4.2 30B | IBM | US | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 58.55 GB, FP8: 30.11 GB, NVFP4: 17.65 GB | D2 (NVFP4), D4 (NVFP4), D8 (NVFP4), C2 (BF16), B1 (FP8) |
| Kimi K2.7-Code | Moonshot AI | CN | [Modified MIT](https://huggingface.co/moonshotai/Kimi-K2.7-Code/blob/main/LICENSE) | code | INT4: 595.2 GB, NVFP4: 595.2 GB | C8 (NVFP4), B8 (INT4) |
| Kimi K3.1-Pro | Moonshot AI | CN | [Kimi K3.1 Pro License](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE) | text, code | MXFP4: 1561.29 GB, NVFP4: 1605.13 GB | A1 (MXFP4), A2 (MXFP4), A4 (MXFP4), A8 (MXFP4), A10 (MXFP4) |
| Kolibri 1.1 | Aleph Alpha | DE | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text, code | FP8: 77.54 GB | D8 (FP8), C2 (FP8), B2 (FP8) |
| Laguna XS 2.1 | Poolside | US | [OpenMDW-1.1](https://openmdw.ai/license/1-1/) | code | BF16: 66.89 GB, FP8: 35.32 GB | D2 (FP8), D4 (FP8), D8 (FP8), C2 (BF16) |
| LightOnOCR-3-4B | LightOn | FR | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | OCR | BF16: 9.08 GB | D2 (BF16), D4 (BF16), D8 (BF16) |
| Luciole-23B-Thinking-1.1 | OpenLLM France and LINAGORA | FR | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 46.43 GB, FP8: 24.8 GB | D2 (FP8), D4 (FP8), D8 (FP8), C2 (BF16), B1 (BF16) |
| Mellum-4b | JetBrains | CZ | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | code | BF16: 8.04 GB | D2 (BF16), D4 (BF16), D8 (BF16) |
| Mellum2.1-12B-A2.5B | JetBrains | CZ | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | code | BF16: 24.3 GB | D2 (BF16), D4 (BF16), D8 (BF16), C2 (BF16) |
| MiniMax-M3.1-Flash | MiniMax | CN | [MiniMax Community License](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash/blob/main/LICENSE) | text | NVFP4: 252.42 GB | C4 (NVFP4), B4 (NVFP4) |
| Ministral 3 14B | Mistral AI | FR | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 27.89 GB, FP8: 15.73 GB | D2 (FP8), D4 (FP8), D8 (FP8), C2 (BF16), B1 (BF16) |
| Mistral 5 Flash (Preview) | Mistral AI | FR | [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md) | text, code | MXFP4+BF16: 258.27 GB | B4 (MXFP4+BF16), B8 (MXFP4+BF16), A1 (MXFP4+BF16), A2 (MXFP4+BF16), A4 (MXFP4+BF16), A8 (MXFP4+BF16), A10 (MXFP4+BF16) |
| Mistral 5 Nano (Preview) | Mistral AI | FR | [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md) | text, code | MXFP4+MXFP8: 63.29 GB | B1 (MXFP4+MXFP8), B2 (MXFP4+MXFP8), B4 (MXFP4+MXFP8), B8 (MXFP4+MXFP8), A1 (MXFP4+MXFP8), A2 (MXFP4+MXFP8), A4 (MXFP4+MXFP8), A8 (MXFP4+MXFP8), A10 (MXFP4+MXFP8) |
| Mistral Large 4 | Mistral AI | FR | [Mistral Ecosystem Open-Weight License](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE) | text | FP8: 1060.55 GB, NVFP4: 610.04 GB | B8 (NVFP4), A1 (FP8), A2 (FP8), A4 (FP8), A8 (FP8), A10 (FP8) |
| Mistral Medium 3.5 | Mistral AI | FR | [Modified MIT](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B/blob/main/LICENSE) | text | FP8: 133.6 GB, NVFP4: 95.2 GB | C2 (NVFP4), C4 (NVFP4), C8 (NVFP4), B1 (NVFP4), B2 (FP8), B4 (FP8) |
| Mistral Small 4 | Mistral AI | FR | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | FP8: 120.9 GB, NVFP4: 70.8 GB | C2 (NVFP4), B1 (NVFP4) |
| Nemotron 3.5 ASR | NVIDIA | US | [OpenMDW-1.1](https://openmdw.ai/license/1-1/) | speech | FP32: 2.55 GB | D2 (FP32), D4 (FP32), D8 (FP32) |
| Nemotron 3.5 Super VL 120B-A12B | NVIDIA | US | [OpenMDW-1.1](https://openmdw.ai/license/1-1/) | text | BF16: 248.91 GB, NVFP4: 75.01 GB | D4 (NVFP4), C2 (NVFP4), B1 (NVFP4) |
| Nemotron OCR v2 | NVIDIA | US | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) | OCR | FP32: 0.34 GB | D2 (FP32), D4 (FP32), D8 (FP32) |
| PaddleOCR-VL 1.6 | Baidu | CN | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | OCR | BF16: 1.92 GB | D2 (BF16), D4 (BF16), D8 (BF16) |
| Parakeet TDT 0.6B v3 | NVIDIA | US | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | speech | FP32: 2.51 GB | D2 (FP32), D4 (FP32), D8 (FP32) |
| PLLuM-12B-2512 | HIVE AI | PL | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text | BF16: 24.5 GB | D2 (BF16), D4 (BF16), D8 (BF16), C2 (BF16), B1 (BF16) |
| Qwen3.6-35B-A3B | Alibaba Qwen | CN | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text, code | BF16: 71.9 GB, FP8: 37.5 GB, NVFP4: 23.4 GB | D2 (NVFP4), D4 (NVFP4), D8 (NVFP4), B1 (FP8), B2 (FP8), B4 (FP8) |
| Qwen3.8-2.4T-A95B | Alibaba Qwen | CN | [Qwen3.8-Max License](https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B/blob/main/LICENSE) | text | BF16: 4892.4 GB, FP8: 2496.1 GB, NVFP4: 1444.5 GB | A1 (NVFP4), A2 (NVFP4), A2 (FP8), A4 (NVFP4), A4 (FP8), A8 (NVFP4), A8 (FP8), A10 (NVFP4), A10 (FP8) |
| Qwen3.8-27B | Alibaba Qwen | CN | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | text, code | BF16: 55.6 GB, FP8: 30.9 GB, NVFP4: 21.9 GB | D2 (NVFP4), D4 (NVFP4), D8 (NVFP4), B1 (FP8) |
| Trinity-Large-Thinking | Arcee AI | US | [OpenMDW-1.1](https://openmdw.ai/license/1-1/) | text | BF16: 797.3 GB, FP8: 403.7 GB, NVFP4: 234.7 GB | C4 (NVFP4), B4 (FP8) |
| Voxtral Mini 4B Realtime | Mistral AI | FR | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | speech | BF16: 8.86 GB | D2 (BF16), D4 (BF16), D8 (BF16) |

## GPU Server Models (32 Servers)

| Vendor | Server Model | Rack Size | Supported Configs |
| --- | --- | --- | --- |
| ASUS | `ESC8000A-E13P` | 4U or 5U | C2, C4, C8, D8 |
| Compal | `SGX30-2` |  | A1, A2, A4, A8, A10 |
| Compal | `SX420-2A` | 4U or 5U | C2, C4, C8, D8, B1, B2, B4, B8 |
| GIGABYTE | `G294-Z42-AAP2` | 2U | C2, C4, D2, D4 |
| GIGABYTE | `G494-SB0-AAP2` | 4U or 5U | B1, B2, B4, B8 |
| GIGABYTE | `G494-ZB4-AAP2` | 4U or 5U | C2, C4, C8, D8 |
| GIGABYTE | `G4L4-AD3-LAX7` |  | A1, A2, A4, A8, A10 |
| GIGABYTE | `G4L4-SD3-LAX7` |  | A1, A2, A4, A8, A10 |
| GIGABYTE | `G4L4-ZD3-LAX7` |  | A1, A2, A4, A8, A10 |
| GIGABYTE | `G894-AD3-AAX7` |  | A1, A2, A4, A8, A10 |
| GIGABYTE | `G894-SD3-AAX7` |  | A1, A2, A4, A8, A10 |
| GIGABYTE | `G894-ZD3-AAX7` |  | A1, A2, A4, A8, A10 |
| GIGABYTE | `XL44-SX2-AAS1` | 4U or 5U | C8 |
| MSI | `S3063G290RAU4` | 2U | C2, C4, D2, D4, B1, B2, B4 |
| MSI | `S5063G480RAE20` | 4U or 5U | B1, B2, B4, B8 |
| MSI | `S6053G480RAU8` | 4U or 5U | C2, C4, C8, D8 |
| MSI | `S6053G481RAU8` | 4U or 5U | C8 |
| Supermicro | `AS-4125GS-TNRT2` | 4U or 5U | D8 |
| Supermicro | `AS-4126GS-NB3RT-LCC` |  | A1, A2, A4, A8, A10 |
| Supermicro | `AS-5126GS-TNRT` | 4U or 5U | B1, B2, B4 |
| Supermicro | `AS-5126GS-TNRT-01-G2` | 4U or 5U | C2 |
| Supermicro | `AS-5126GS-TNRT2` | 4U or 5U | C2, C4, C8, D8, B1, B2, B4, B8 |
| Supermicro | `AS-8126GS-NB3RT` |  | A1, A2, A4, A8, A10 |
| Supermicro | `SYS-222C-TN` | 2U | D2, D4 |
| Supermicro | `SYS-222H-TN` | 2U | D2 |
| Supermicro | `SYS-422GA-NRT-01-G2` | 4U or 5U | C4 |
| Supermicro | `SYS-422GL-NR` | 4U or 5U | C2, C4, C8, D8, B1, B2, B4, B8 |
| Supermicro | `SYS-422GS-NB3RT-ALC` |  | A1, A2, A4, A8, A10 |
| Supermicro | `SYS-422GS-NB3RT-LCC` |  | A1, A2, A4, A8, A10 |
| Supermicro | `SYS-521GE-TNRT` | 4U or 5U | C2, C4, C8, D8, B1, B2, B4, B8 |
| Supermicro | `SYS-522GA-NRT` | 4U or 5U | C2, C4, C8, D8 |
| Supermicro | `SYS-822GS-NB3RT` |  | A1, A2, A4, A8, A10 |

## Related Guides

- [LLM hardware requirements](https://belon.ai/en/blog/llm-hardware-requirements/)
- [LLM sizing checklist: what to send an engineer](https://belon.ai/en/blog/on-premise-llm-sizing-checklist/)
- [When owned GPUs pay back vs cloud LLM APIs](https://belon.ai/en/blog/llm-api-costs-when-owned-gpus-pay-back/)
- [Figures and sources](https://belon.ai/en/figures-and-sources/)

## Licence & Attribution

Dataset released under [CC-BY-4.0](LICENSE). NVIDIA, HGX, and RTX PRO are trademarks of NVIDIA Corporation.
