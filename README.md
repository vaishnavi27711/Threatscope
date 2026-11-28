# ThreatScope

A phishing URL detector built with Python, Flask and React. ThreatScope is a work in progress. I'm rebuilding the model on my own dataset, and next I plan to build an evasion lab that attacks the detector with modified URLs.

## What It Does

- Extracts 12 signals from a URL: domain structure, HTTPS, URL length, and page link patterns
- Trains a scikit-learn Random Forest on those signals
- Provides a Flask API that returns a risk score with flags, and React components for URL scanning, plus a Levenshtein-distance check for brand lookalike domains

## Results So Far

- About 95% test accuracy on the UCI Phishing Websites dataset
- Tested on 30 live OpenPhish URLs, where it marked only 2 as Suspicious and none as Phishing. This is likely because the training data predates current free-hosting phishing pages.

## In Progress

- Rebuilding the model on my own dataset

## Next

- Evasion lab: modify phishing URLs (lookalike characters, free-host subdomains, long paths, added keywords), measure which ones slip past the model, and retrain on them

## Limitations

Modified URLs are assumed to stay phishing, but this can't be proven. They are only strings and are never fetched or visited.

## Tech Stack

Python, Flask, scikit-learn, React

## Author

Vaishnavi, Computer Engineering student at PVG COET, Pune.
[LinkedIn](https://www.linkedin.com/in/vaishnavi-karande-b79284343)
