# French tagger

Part-of-speech tagging model for transcriptions of spoken French in [Phonometrica](https://www.phonometrica-ling.org). It gives each word its part of speech, its lemma and its morphological features, with the labels of [Universal Dependencies](https://universaldependencies.org/u/pos/). It does not need punctuation, and can process hesitations and repetitions.

## Installation

In Phonometrica, choose `Speech > Tag transcriptions...`, click on **Download...** next to the model, and select **French (spoken)**. The plugin itself is very small; the file of the model (225 MB) is downloaded separately, only once.

You can also choose `Tools > Plugins > Install plugin from GitHub...` and enter the address <https://github.com/jeychenne/french-tagger>. The model is then downloaded the first time that you use it.

In a script, use the name of the model:

```
tag_layer(annot, "transcription", model = "tagger-french")
```

## Training data and accuracy

The model is based on [CamemBERTv2](https://huggingface.co/almanach/camembertv2-base). It was trained on the spoken French treebanks [Rhapsodie](https://universaldependencies.org/treebanks/fr_rhapsodie/) and [ParisStories](https://universaldependencies.org/treebanks/fr_parisstories/) (about 51,000 words). The following results were obtained on recordings that were not used for the training:

| Corpus | Part of speech | Lemma | Features |
| :--- | ---: | ---: | ---: |
| Rhapsodie | 98.4% | 98.7% | 94.8% |
| ParisStories | 98.4% | 99.2% | 94.5% |

Accuracy may be lower for other varieties of French or other transcription conventions.

## License and citation

The model is distributed under the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license. See [LICENSE.md](LICENSE.md) for its sources. If you use it in a publication, please cite:

> Eychenne, J. (2026). *Part-of-speech tagger for spoken French* (version 1.0) [Model]. https://github.com/jeychenne/french-tagger
>
> Antoun, W., Kulumba, F., Touchent, R., de la Clergerie, É., Sagot, B. & Seddah, D. (2024). CamemBERT 2.0: A Smarter French Language Model Aged to Perfection. arXiv:2411.08868.
