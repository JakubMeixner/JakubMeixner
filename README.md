# Jakub Meixner

**Machine learning engineer and researcher · Multimodal LLMs and inference**

I work on multimodal LLM fine-tuning, evaluation, and efficient model serving. My experience includes multi-GPU experiments and inference optimization with vLLM and llama.cpp, including batching and KV caching.

Warsaw, Poland · [LinkedIn](https://www.linkedin.com/in/jmeixner/) · [ORCID](https://orcid.org/0009-0009-5293-8731)

## Core tech stack

| Area | Technologies |
| --- | --- |
| Programming and querying | Python, SQL, Bash |
| Data and scientific computing | pandas, NumPy, SciPy |
| Machine learning libraries | PyTorch, scikit-learn, Hugging Face Transformers and Datasets |
| Quantum computing | Qiskit |
| Environments and collaboration | conda, Git, GitHub |
| APIs and containers | FastAPI, Docker, Docker Compose |

## Past job experience

- **Samsung R&D Institute Poland · Machine Learning Engineer / Researcher · 2026.** Multimodal LLM fine-tuning and evaluation, inference optimization, and containerized FastAPI services.
- **MagTop · Computer vision research · Jan 2025–Feb 2026.** Built training and validation pipelines for custom datasets and profiled CPU/GPU workloads.
- **IDEAS NCBR · Machine learning research · Sep 2023–Mar 2025.** Worked on diffusion models, computer-vision benchmarking, and foundation models for physics on cloud and HPC systems.
- **Institute of Molecular Physics, Polish Academy of Sciences · Data Science Intern · Mar 2022–Mar 2024.** Analyzed experimental materials data and built regression models for transistor candidate design.

## Research

Selected publications · [Google Scholar](https://scholar.google.com/citations?user=yWLO4WMAAAAJ)

| Name | Year | Citations |
| --- | ---: | ---: |
| [Neural Estimation of Crystallographic Orientation from Rotating-Substrate RHEED with Limited Training Data: Application to CdTe Thin Films](https://doi.org/10.1021/acsami.6c15520) | 2026 | 1 (preprint) |
| [Beyond Blur: A Fluid Perspective on Generative Diffusion Models](https://openaccess.thecvf.com/content/ICCV2025/papers/Gruszczynski_Beyond_Blur_A_Fluid_Perspective_on_Generative_Diffusion_Models_ICCV_2025_paper.pdf) | 2025 | 5 (preprint) |
| [Magnetic properties and structural phase transition in ultrathin fcc Fe(111) and bcc Fe(111) films: First-principles study](https://doi.org/10.1016/j.jmmm.2023.171597) | 2024 | 9 (preprint) |
| [Structural and Magnetic Properties of Ultrathin Films Calculated from First-Principles](https://doi.org/10.1109/INTERMAGShortPapers61879.2024.10576826) | 2024 | 1 |

*Years refer to the linked publications. Citation counts come from a Google Scholar snapshot, with preprint entries marked above.*

## AI and LLM tech stack

| Area | Tools and methods | Use and context |
| --- | --- | --- |
| Multimodal fine-tuning and evaluation | NVIDIA multi-GPU systems | Fine-tuned multimodal models and used vision-language models as judges in a past role. |
| LLM serving | vLLM, llama.cpp | Worked on inference engine migration, batching, and KV caching in a past role. |
| Vision-language prototypes | Google Gemini, Meta SAM 3 | Image question answering and prompt-based segmentation in the [VisSegBud team backend](https://github.com/ReadHegel/warsaw-ai-hackathon/blob/master/src/API/app.py?plain=1). |
| Document extraction | PyMuPDF, Tesseract, Mistral Small 3.2 24B Instruct, JSON Schema | [PDF Parsoinator](https://github.com/JakubMeixner/PDF-Parsoinator#readme) combines local OCR and extraction rules with a hosted model fallback and validates the resulting JSON. |
| Extraction evaluation | Field micro-F1, exact JSON matching | Compared extracted fields and complete records with reference outputs using the [PDF Parsoinator evaluator](https://github.com/JakubMeixner/PDF-Parsoinator/blob/main/evaluate.py?plain=1). |
| Translation evaluation | COMET, SacreBLEU | Scored translation outputs with COMET, BLEU, and chrF in a [workshop notebook](https://github.com/JakubMeixner/Allegro-tutorial-machine-translation/blob/main/tutorial_multislav.ipynb?short_path=0). |
| Experiment tracking | Weights & Biases | ML experiment tracking. |

## Hackathon projects

- **PDF Parsoinator · HackNation 2026.** A Python pipeline that turns Polish procurement PDFs into validated JSON using OCR, extraction rules, and a Mistral fallback. A recorded hybrid run scored **95.54% field micro-F1 on 210 labeled public PDFs** against the published references. [Code](https://github.com/JakubMeixner/PDF-Parsoinator) · [Browser demo with local OCR and rules](https://jakubmeixner.github.io/PDF-Parsoinator/) · [Benchmark](https://github.com/JakubMeixner/PDF-Parsoinator/blob/main/benchmarks/azure-226-live.json)
- **VisSegBud · November 2025.** Our team combined Gemini 3 Pro and SAM 3 to answer questions about construction-site imagery and segment objects. **2nd place, AI Clearing track, Warsaw.AI Hackathon 2025.** [Team repository](https://github.com/ReadHegel/warsaw-ai-hackathon) · [Organizer results](https://hackathon.warsaw.ai/wyniki-hackathonu-2025/)
- **ERP Production Scheduling · QPoland Quantum Hackathon 2026.** An outage-aware production scheduling demo built with React and FastAPI around a QUBO formulation. I integrated the optional VeloxQ backend and validated its outputs against exact classical schedules. [Code](https://github.com/JakubMeixner/quantum-erp-hackathon) · [Merged PR](https://github.com/JakubMeixner/quantum-erp-hackathon/pull/1)
- **Data without Face · HackNation 2025.** I contributed ML engineering to a Polish text anonymization project with team Hallucination Nation. The demo used Microsoft Presidio and custom rules. The team also tested HerBERT-Large for named-entity recognition. [Pinned fork](https://github.com/JakubMeixner/Data_without_Face) · [Team repository](https://github.com/Mlynek4/Data_without_Face)
- **Quantum Refinement · QL Future Health & Safety Hackathon 2025.** Our team, Per Quantum Ad Astra, built a two-stage PathMNIST classifier for colorectal tissue images using a convolutional network and a photonic refinement layer. **3rd place.** [Code](https://github.com/JakubMeixner/quantum_refinement) · [Organizer results](https://qlfuture.eu/edition2025/)

## Coursera certificates

- **IBM · [Deep Learning with PyTorch](https://www.coursera.org/account/accomplishments/verify/8EA64JJOV9XW)** · July 2025
- **IBM · [Deep Learning with Keras and Tensorflow](https://www.coursera.org/account/accomplishments/verify/FJRLUPHQISR0)** · July 2025
