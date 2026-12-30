# Notebook models

Two open models that Notebook downloads for its search by meaning. The files are in the
[releases](https://github.com/davidpovarsky/notebook-models/releases), and the app checks the size and SHA-256 of each
before using it. The models run on the device.

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `bge-m3-model.onnx` | 432017499 | `842b9ac6ef7ab08e9976079f9316cc39e7d680ebda677699b2f48c7a770028fa` |
| `bge-m3-tokenizer.json` | 7846349 | `7a5cd5d05708e1d7ae985f597a41c58904d47b90f6cd326291486569bac04664` |
| `neodictabert-bilingual-embed-model.onnx` | 364562919 | `2a9314f55fe32f39dd7743101d299812ac9c7e572159b46d0d9b75b2512b1907` |
| `neodictabert-bilingual-embed-tokenizer.json` | 3375427 | `d491690794a1abea341790598b8d55d581c2d33b1e3e282d2666641f1b4e35ac` |

## BGE-M3

[BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3) by the Beijing Academy of Artificial Intelligence, revision
`5617a9f61b028005a4858fdac845db406aefb181`, under the MIT licence ([LICENSE-bge-m3](LICENSE-bge-m3)).

Changed here: only the vocabulary for Hebrew and Latin letters, digits and punctuation was kept, and the network was
written as an ONNX file with 8-bit weights.

## NeoDictaBERT-bilingual

[dicta-il/neodictabert-bilingual-embed](https://huggingface.co/dicta-il/neodictabert-bilingual-embed), the sentence
embedding model of [Dicta](https://dicta.org.il), revision `1da86250a8021a7f7c3e427defbd9604fdb16c25`, under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Changed here: the weights were rounded to one byte each, and the network was written as an ONNX file together with the
mean of the words. The tokenizer is unchanged.

Neither BAAI nor Dicta made or endorses these copies.
