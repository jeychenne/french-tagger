# License and attribution

The model `tagger-fr-camembertv2-v1-f16.gguf` is distributed under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0): <https://creativecommons.org/licenses/by-sa/4.0/>

© 2026 Julien Eychenne

It is adapted from the following works:

- **CamemBERTv2** ([almanach/camembertv2-base](https://huggingface.co/almanach/camembertv2-base)), a language model by Antoun et al. (2024), distributed under the MIT license.
- **UD_French-Rhapsodie**, by Kim Gerdes, Sylvain Kahane, Mariam Nakhlé, Chunxiao Yan, Aline Etienne, Marine Courtin and Bruno Guillaume ([CC BY-SA 4.0](https://universaldependencies.org/treebanks/fr_rhapsodie/)).
- **UD_French-ParisStories**, by Kim Gerdes, Sylvain Kahane, Menel Mahamdi and Bruno Guillaume ([CC BY-SA 4.0](https://universaldependencies.org/treebanks/fr_parisstories/)).
- **UD_French-GSD** ([CC BY-SA 4.0](https://universaldependencies.org/treebanks/fr_gsd/)): McDonald et al. (2013), *Universal Dependency Annotation for Multilingual Parsing*, ACL 2013; Guillaume, de Marneffe & Perrier (2019), *Conversion et améliorations de corpus du français annotés en Universal Dependencies*, Traitement Automatique des Langues 60(2).

The following changes were made: CamemBERTv2 was fine-tuned on Rhapsodie and ParisStories to predict parts of speech, lemmas and morphological features; lists of words from these two treebanks and from GSD were added, with their lemmas; the weights were converted to the GGUF format, as 16-bit floating-point numbers.
