# M2M100 418M CTranslate2 int8 HarmonyOS

This repository stores a GitHub Releases copy of a CTranslate2 int8 runtime package converted from `facebook/m2m100_418M` for HarmonyOS offline text translation.

## Source Model

- Source model: https://huggingface.co/facebook/m2m100_418M
- Source license: MIT
- Original task: multilingual machine translation

## Runtime Format

The downloadable package is not the original PyTorch model. It is a pre-converted CTranslate2 int8 runtime package intended to be downloaded by a HarmonyOS app and loaded locally through CTranslate2 + SentencePiece native runtime.

## Release Asset

Download the runtime package from GitHub Releases:

- `m2m100-418m-ctranslate2-int8-harmonyos.tar.gz`
- `m2m100-418m-ctranslate2-int8-harmonyos.tar.gz.sha256`

The archive contains:

- `model.bin`
- `config.json`
- `shared_vocabulary.json`
- `sentencepiece.bpe.model`
- `vocab.json`
- `tokenizer_config.json`
- `special_tokens_map.json`
- `README.md`
