# TASK-012 · Validate three local medical references

## Validate three local medical references · 2026-12-19T06:04:49Z

The compatibility audit checked the three specified local model paths. 1 of three passed structural and native input checks. Each eligible reference must also render all views and generate successfully before any result is admitted. A failed or partial run cannot stand in for a clinical score. No reference received an adapter or a clinical calibration pass.

The seven tasks use the same 39,151 clinical questions in each prompt style. Analyze raw and structured answers independently with the first-generation parser. Count every unparsed decision as wrong. Keep the nested DDI skin-tone subgroup separate. No constrained retries or replacements are allowed. The complete eight-rank prediction receipt precedes the label join for each model.

| Key | Display name | Path | Architecture | Local weights | Manifest SHA-256 | Status |
| --- | --- | --- | --- | --- | ---: | ---: |
| lingshu_7b | Lingshu-7B | /225045038/models/Lingshu-7B | Qwen2_5_VLForConditionalGeneration | 4 shards, 729 tensors, 16,584,333,312 weight bytes | e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56 | READY |
| hulu_med_7b | Hulu-Med-7B | /225045038/models/Hulu-Med-7B | HulumedQwen2ForCausalLM | 4 shards, 779 tensors, 16,089,489,888 weight bytes | d26b54f79c796d6667a0378aa511d0c39f4739d45d5e6280b5eb5cbb155fe0b4 | UNAVAILABLE |
| llava_med_mistral_7b | LLaVA-Med-v1.5-Mistral-7B | /225045038/models/llava-med-v1.5-mistral-7b | LlavaMistralForCausalLM | 4 shards, 686 tensors, 15,132,438,528 weight bytes | 9a66825819cd641e765f75c4838182ddc717f69054514361ecf727a8e807631d | UNAVAILABLE |

| Key | Stage | Diagnostic | Receipt SHA-256 |
| --- | --- | --- | ---: |
| lingshu_7b | native input checks | Eligible for the common single and dual image generation check. | 746580c262a4b7427b6936aba219ecdef92771c66ea66b7556187a35cf299b7f |
| hulu_med_7b | native configuration | ValueError The repository /225045038/models/Hulu-Med-7B contains custom code which must be executed to correctly load the model. You can inspect the repository content at /225045038/models/Hulu-Med-7B . You can inspect the repository content at [URL] Please pass the argument 'trust_remote_code=True' to allow custom code to be run. | fa8f9659c71deb60ed65fa5ed8c0789c7cbc68fe007fb4b4cc6e7de527b16a53 |
| llava_med_mistral_7b | native configuration | ValueError The checkpoint you are trying to load has model type 'llava_mistral' but Transformers does not recognize this architecture. This could be because of an issue with the checkpoint, or because your version of Transformers is out of date. You can update Transformers with the command 'pip install --upgrade transformers'. If this does not work, and the checkpoint is very new, then there may not be a release version that supports this model yet. In this case, you can get the most up-to-date code by installing Transformers from source with the command 'pip install git+[URL] | 7c322bf9c658873b444035314943dff7f2317dba5d7fe7e413e719fb53f3fd8b |

We separately checked the installed vLLM registry. Qwen2_5_VLForConditionalGeneration was registered. HulumedQwen2ForCausalLM and LlavaMistralForCausalLM were both absent. To distinguish a disabled custom loader from an unusable model, we also ran the local Transformers loading paths offline, including the provided Hulu-Med code, without reading any clinical images or joining labels.

Hulu-Med configuration and model construction on the meta device succeeded. In the base environment processor import failed with ImportError libGL.so.1: cannot open shared object file: No such file or directory. Restoring the existing project headless OpenCV dependency allowed processor construction. Passing in-memory image objects failed with TypeError Object of type Image is not JSON serializable. We then used actual local file paths as in the provided image example. Both one and two synthetic 224 by 224 inputs failed with KeyError 'common_kwargs' in processing_hulumed.py, _merge_kwargs, line 829, while indexing the modality annotations on this Transformers build. LLaVA-Med configuration still failed with the llava_mistral ValueError recorded above. Its AutoProcessor path returned a text-only LlamaTokenizer. Neither architecture was substituted or patched, and neither has a score.

| Local launch check | Result SHA-256 | Check SHA-256 | Guard SHA-256 |
| --- | ---: | ---: | ---: |
| compat | 09f5d5ca101b92118bdd3cd424c3fec9822ac77127689e38355841694c752ab1 | ca4ad756d80277d950ca295d090b40dba97c84952086602f81b0a3c5dd015839 | ed33ce988905c7378e39338e008f7c1e479390f0b21deaedfd075fd1b64955ed |
| dependencies | eca68cb3153ca71239c9060bfa2e7c598b3c58e7129d92fb8ae3052e33a1d5b0 | 528a1761161924502c8aa83eb8458059ea7cc725293438ffddd7c86ac3b3cff7 | 52c7492be87e4be5c286226310f5da9dd4d2c8778e8a910fa9b432099d49b763 |
| templates | 127b650056d1df089b52fcfdd63bb4054f7ef976f266e4720e6380bc37959b92 | 8f2c0d36c804ec97114789b14053db7645fb3fcaebd21afe315dc5e5f4c12c5b | 8f8638d81198c847307333e088ce100e987810c08839cf8edc1fd0253f8db245 |

Local manifest digests cover verified weight, tokenizer and configuration file bytes. They do not identify an upstream Hub revision. Package versions are {'safetensors': '0.7.0', 'torch': '2.10.0', 'transformers': '5.5.0.dev0', 'vllm': '0.17.1'}. Code revision a039f0184e0110618d3d179cf41a716662f3990e. Inspection SHA-256 7f346b49c43ba74ca20e853cc9c56ab797526a798cff1dfec6328e5c921a39f1. Model inventory SHA-256 e1e13b203c2cd58d45c7166cf9e61669605c76c8894002557ab28c71fa88087e.

## Start Lingshu-7B zero-shot evaluation · 2026-12-19T06:05:03Z

Eight workers use the original clinical questions and both fixed prompt styles. No labels enter the inference process. Each worker runs synthetic one-view and two-view checks before opening the evaluation input manifests. Model manifest digest e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56.
