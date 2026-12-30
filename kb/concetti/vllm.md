---
name: vLLM
aliases: [vLLM, vllm-project, PagedAttention, inference engine open source, motore di inferenza open source]
categoria: infrastruttura
created: 2026-12-30
last_updated: 2026-12-30
---

# vLLM

## Cos'e'

vLLM e' un motore open source per l'[inference](./inference.md) e il serving di [LLM](./llm.md), nato nel 2023 al Sky Computing Lab dell'UC Berkeley a partire dal paper "Efficient Memory Management for Large Language Model Serving with PagedAttention" (Kwon et al.). E' oggi uno dei due o tre motori di riferimento per chi vuole servire modelli open weight (famiglie Llama, Qwen, Mistral, DeepSeek, Gemma e decine di altre) in produzione senza dipendere da un'API gestita da un vendor, insieme a progetti come TensorRT-LLM (Nvidia), SGLang e TGI (Hugging Face). Il progetto vive sotto l'ombrello della PyTorch Foundation, con contributi da decine di aziende (Nvidia, AMD, Intel, Red Hat, IBM, Anyscale, Roblox) oltre che dalla comunita' accademica originaria.

La ragione per cui vLLM conta nel panorama AI del 2026 e' infrastrutturale piu' che algoritmica: non propone una nuova architettura di modello, ma risolve il problema ingegneristico di servire modelli esistenti a costo per token minimo e throughput massimo, lo stesso problema che — secondo le cifre riportate in aula da Greg Brockman nel processo Musk v. Altman — ha reso l'inference la voce di spesa dominante dei laboratori AI rispetto al training una tantum. vLLM espone un server HTTP compatibile con l'API REST di OpenAI (endpoint `/v1/completions`, `/v1/chat/completions`) e, dalla release 0.36.0 di dicembre 2026, anche con l'API Messages di Anthropic (`/v1/messages`), il che lo rende un sostituto drop-in per chi vuole eseguire un modello open weight dietro un client gia' scritto per una di quelle due API.

## Come funziona

**PagedAttention.** L'innovazione fondativa del progetto affronta un problema concreto: la KV cache di ogni richiesta (vedi [inference](./inference.md) per la definizione) viene tradizionalmente allocata come blocco di memoria contiguo e pre-dimensionato per la lunghezza massima della sequenza, anche quando la sequenza reale e' molto piu' corta. Questo produce frammentazione interna ed esterna pesante: nei motori di serving pre-2023, tipicamente solo il 20-40% della memoria GPU allocata alla KV cache veniva effettivamente usata. PagedAttention prende in prestito l'idea della memoria virtuale paginata dai sistemi operativi: la KV cache di ogni sequenza e' divisa in blocchi di dimensione fissa, non necessariamente contigui in memoria fisica, con una tabella di mappatura logica-fisica per ogni richiesta. Il risultato misurato nel paper originale e' una riduzione dello spreco di memoria a meno del 4%, che si traduce direttamente in batch piu' grandi e throughput piu' alto a parita' di hardware.

**Continuous batching.** I motori di serving precedenti processavano le richieste a batch statici: un gruppo di richieste entrava insieme ed il motore aspettava che tutte finissero prima di accettarne di nuove, lasciando GPU inattiva per le sequenze che terminavano prima delle altre. vLLM implementa invece lo scheduling iterativo (noto anche come continuous o in-flight batching): ad ogni step di decodifica, il motore puo' rimuovere dal batch le sequenze completate e inserirne di nuove, mantenendo il livello di parallelismo costante. Combinato con PagedAttention, questo produce i guadagni di throughput aggregato (5-20x rispetto a batching naive) citati nella letteratura sul serving.

**Parallelismo e scheduling.** Per i modelli che non entrano in una singola GPU, vLLM supporta tensor parallelism (ogni layer e' diviso tra piu' GPU, con comunicazione all-reduce ad ogni forward pass) e pipeline parallelism (layer diversi su GPU diverse, con microbatching per saturare la pipeline). Il chunked prefill divide il forward pass di prefill di richieste con prompt molto lunghi in pezzi piu' piccoli, intercalati con gli step di decode di altre richieste, cosi' da evitare che un singolo prompt lungo blocchi la latenza di tutte le altre richieste in coda. Il prefix caching riconosce prefissi condivisi tra richieste diverse (tipicamente lo stesso system prompt o lo stesso contesto RAG) e riusa la KV cache gia' calcolata invece di ricomputarla, un'ottimizzazione che nei carichi agentici — dove lo stesso contesto viene riletto ad ogni passo di un ciclo tool-use — puo' valere una frazione sostanziale del costo totale.

**Quantizzazione e precisione numerica.** vLLM supporta l'esecuzione in bfloat16/fp16 nativo e un ampio ventaglio di schemi di quantizzazione per ridurre l'impronta in memoria: GPTQ e AWQ (pesi a 4 bit con calibrazione post-training), INT8, FP8 (nativo sulle GPU Hopper di Nvidia) e, dalla release 0.36.0, NVFP4 per la KV cache in configurazioni di attenzione full su GPU Hopper, oltre all'attenzione FP8-KV abilitata tramite FlashAttention 4. Ogni schema di quantizzazione piu' aggressivo scambia una piccola perdita di qualita' (tipicamente 1-3% su benchmark standard per INT4/FP8 ben calibrati) con un dimezzamento o piu' della memoria richiesta, permettendo di servire modelli piu' grandi su hardware piu' piccolo o di aumentare la dimensione del batch a parita' di GPU.

**Decoding speculativo e LoRA multi-tenant.** vLLM implementa speculative decoding (un modello draft piccolo propone piu' token, il modello target li verifica in un solo forward pass, vedi [inference](./inference.md)) e il serving multi-LoRA: piu' adapter LoRA fine-tuned su un singolo modello base possono essere serviti simultaneamente dallo stesso processo, scambiando gli adapter per richiesta senza dover caricare copie separate del modello base in memoria — un pattern utile per chi serve molte varianti fine-tuned (una per cliente, una per lingua, una per dominio) su una base condivisa.

**Backend hardware.** Il motore non e' vincolato a Nvidia: oltre alle GPU CUDA, supporta AMD ROCm, Intel XPU (Gaudi e GPU datacenter Intel), AWS Neuron (Trainium/Inferentia) e TPU Google tramite backend dedicati, un'astrazione che permette di portare lo stesso stack di serving su hardware eterogeneo senza riscrivere la logica applicativa.

## Varianti / approcci

Il panorama dei motori di inference open source si e' consolidato nel 2026 intorno a poche alternative con compromessi diversi. TensorRT-LLM (Nvidia) ottiene tipicamente le latenze piu' basse su GPU Nvidia grazie a kernel compilati ad hoc per ogni combinazione modello-hardware, al prezzo di un ciclo di build piu' rigido e di un vincolo stretto all'ecosistema Nvidia. SGLang, nato anch'esso in ambito accademico (Stanford/UC Berkeley), compete con vLLM su throughput e aggiunge un linguaggio di programmazione per orchestrare chiamate strutturate e control flow complesso (utile per pipeline agentiche con molte chiamate concatenate). Text Generation Inference (TGI, Hugging Face) punta all'integrazione piu' stretta con l'ecosistema Hugging Face Hub. llama.cpp resta il riferimento per l'inference locale su CPU e GPU consumer, con un target di deployment (laptop, edge, dispositivi con poca VRAM) diverso da quello di vLLM, pensato per serving a scala di datacenter.

All'interno di vLLM stesso, la distinzione piu' rilevante per chi lo adotta e' tra il motore "V1" — l'architettura di scheduling ed esecuzione introdotta a meta' 2024 per sostituire il design originale, con scheduler riscritto per ridurre overhead Python e migliorare la sovrapposizione tra CPU e GPU — e le estensioni successive (chunked prefill, speculative decoding, disaggregated prefill/decode, in cui le due fasi dell'inference vengono eseguite su pool di GPU separati e dimensionati indipendentemente, dato che prefill e decode hanno profili di carico molto diversi).

## Quando usarlo

vLLM e' la scelta di default quando si deve servire un modello open weight in produzione con throughput e costo per token competitivi, e si ha bisogno di un'interfaccia compatibile con le API OpenAI o Anthropic per riusare client e tooling esistenti senza riscriverli. E' particolarmente indicato quando il carico e' multi-tenant (molte richieste concorrenti, eventualmente con adapter LoRA diversi) o quando il context e' lungo e ripetuto (prefix caching su system prompt o contesti RAG condivisi). Non e' la scelta giusta per l'inference locale su un singolo laptop senza GPU dedicata (li' llama.cpp resta piu' adatto) ne' per chi cerca la latenza assoluta minima su un singolo modello fissato su hardware Nvidia dedicato, dove un motore compilato ad hoc come TensorRT-LLM puo' avere un vantaggio. Per chi parte da zero senza competenze di infrastruttura GPU, le API gestite dei vendor restano piu' semplici operativamente; vLLM diventa rilevante quando il volume di richieste rende conveniente portare il serving in casa, o quando serve controllo completo sui pesi del modello (compliance, dati sensibili, fine-tuning proprietario).

## Esempi pratici

Avvio di un server compatibile OpenAI per un modello Hugging Face in una riga:

```
pip install vllm
vllm serve meta-llama/Llama-3.1-8B-Instruct --port 8000
```

Il server espone `http://localhost:8000/v1/chat/completions`: qualunque client scritto per l'API OpenAI (incluso l'SDK ufficiale `openai`, puntato su `base_url="http://localhost:8000/v1"`) funziona senza modifiche. Dalla 0.36.0, lo stesso server espone anche `/v1/messages` per i client scritti per l'API Messages di Anthropic.

Serving multi-LoRA (piu' adapter sullo stesso modello base, utile per servire varianti fine-tuned per cliente o lingua senza duplicare la memoria del modello base):

```
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --enable-lora \
  --lora-modules cliente-a=/path/to/adapter-a cliente-b=/path/to/adapter-b
```

Serving distribuito su piu' GPU con tensor parallelism per un modello che non entra in una singola scheda:

```
vllm serve Qwen/Qwen4-35B-A3B --tensor-parallel-size 4
```

## Letture

- [vLLM — documentazione ufficiale](https://docs.vllm.ai)
- [Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention" (2023)](https://arxiv.org/abs/2309.06180)
- [GitHub Releases — vllm-project/vllm v0.36.0](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)

## Aggiornamenti

### 2026-12-30

Prima menzione nel digest: vLLM rilascia la versione 0.36.0 (25 dicembre), con supporto Qwen4 MoE su NVIDIA/AMD ROCm/Intel XPU, attenzione FP8-KV via FlashAttention 4, KV cache NVFP4 e un nuovo frontend Rust con endpoint compatibili con l'API Messages di Anthropic. [Digest 2026-12-30](../../digest/2026/12/30.md)
