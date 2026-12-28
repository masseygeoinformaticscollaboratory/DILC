# DILC: Disaster Impact Location Corpus

This repository contains annotated data from 19 major natural disasters spanning 11 countries, covering both native and non-native English speaking regions from social media (X/tweet). Data is annotated with two types of entities, impacts (e.g., casualties, injuries, infrastructure/utility damage) and their corresponding impacted locations. The dataset is designed to support research in disaster response, georeferencing, and the development of machine learning/LLM models for location-aware impact assessment.

<p align="center">
  <img src="Brat_Example.png" alt="Tweet Annotation Example" width="800"/>
  <br>
  <em>Example of a tweet annotated for impacted location and impact type.</em>
</p>

## Data release

This dataset is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/legalcode).

The data is in `data/DILC.jsonl`. Each line is one tweet with these fields:

- `tweet_id`: the ID of the tweet, stored as text.
- `Impact`: a list of the impacts in the tweet (e.g., casualties, injuries, damage).
- `Impacted_location`: a list of the locations where those impacts happened.

Each impact and location has:

- `text`: the labelled words as they appear in the tweet.
- `start` and `end`: their character positions in IDRISI's tweet text, counted from 0. `end` is not included.

A tweet without a label has an empty list. For example (spread over several lines to make it easier to read):

```json
{
  "tweet_id": "798759186456662016",
  "Impact": [
    {"text": "unsafe", "start": 40, "end": 46}
  ],
  "Impacted_location": [
    {"text": "Wellington", "start": 8, "end": 18}
  ]
}
```

Note:

- IDRISI's text contains some broken emojis. Repairing them, or changing the text in any other way, will shift the index position.
- Excel rounds long numbers, so import `tweet_id` as text.

## Getting the tweet text

The tweet text is not included. It can be retrieved from the English files of [IDRISI-D](https://github.com/rsuwaileh/IDRISI) (`LMD/data/EN`) by matching `tweet_id`:

1. Download this repository.
2. Open `add_text_from_idrisi.ipynb` in Jupyter and run all the cells.

The notebook downloads the IDRISI files, adds the text, disaster event and [HumAID](https://crisisnlp.qcri.org/humaid_dataset) class to each tweet, checks every position, and saves a local copy. No X account is needed. Please do not republish that copy.

## Changes in this version

DILC is now in JSONL format, like IDRISI, and its tweet IDs match the IDRISI release. `tweet_id_corrections.csv` lists the old and corrected IDs. The tweet text has been removed, and the labels are unchanged.

## Source

The tweets were selected from [IDRISI-D](https://github.com/rsuwaileh/IDRISI) (Suwaileh et al., 2023), which is also licensed under CC BY 4.0. We added our own annotations. We do not release the tweet text, user identifiers or IDRISI-D's location labels. Tweet IDs and the words quoted from tweets remain subject to [X's developer terms](https://docs.x.com/developer-terms/agreement-and-policy).

## Citation

If you use this repository, code, annotations, or derived data, please cite:

Hameed, S. N., Ranathunga, S., Prasanna, R., Stock, K., & Jones, C. B. (2025). *Extracting Disaster Impacts and Impact Related Locations in Social Media Posts Using Large Language Models*. arXiv preprint arXiv:2511.21753. https://arxiv.org/abs/2511.21753

> Note: The related paper is currently under review. In the meantime, please cite the arXiv version above.

Please also cite IDRISI-D, the source of the tweets.

## References

Suwaileh, R., Elsayed, T., & Imran, M. (2023). IDRISI-D: Arabic and English Datasets and Benchmarks for Location Mention Disambiguation over Disaster Microblogs. In *Proceedings of ArabicNLP 2023* (pp. 158–169). https://doi.org/10.18653/v1/2023.arabicnlp-1.14

## Acknowledgements

This project was partially supported by QuakeCoRE, a New Zealand Tertiary Education Commission-funded Centre of Research Excellence, and by Massey University.
