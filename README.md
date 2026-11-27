# ThreatScope

A phishing URL detector built with Python and Flask. ThreatScope is a work in progress. I'm extending it into an evasion lab: a tool that attacks my own detector with modified URLs, measures where it fails, and retrains it to close those gaps.

## Current Features

- URL-based phishing detection through a Flask backend
- Random Forest classifier trained on legitimate and phishing URL data

## Evasion Lab (Planned)

The goal is a before and after result, not another classifier.

1. Take phishing URLs the detector already catches
2. Apply realistic URL-level changes to them, grouped into families:
   - Host manipulation: free-host swaps, brand names in subdomains, subdomain depth, TLD swaps
   - Lexical padding: path padding, keyword changes, hyphens
   - Obfuscation: `@` userinfo tricks, IP or hex hosts, URL encoding, unusual ports, lookalike characters
3. Score every variant with the same feature pipeline used in production
4. Measure the evasion rate per technique and per family
5. Retrain the detector on some families and test it on families it has not seen
6. Compare the original and hardened models on evasion rate, false alarms on legitimate URLs, and recall on a fresh phishing feed

Holding out entire attack families is deliberate. If hardening only helps against techniques the model was trained on, it has memorised the generator rather than improved.

## Limitations

- Variants are assumed to remain phishing, but this cannot be proven. Only techniques seen in real phishing feeds are used.
- URL-only models are easy to evade, so a high evasion rate is expected and is a finding, not a failure.
- Hardening will trade some false alarms for recall, and both are reported.
- Variants are only strings. They are never registered, resolved, or fetched. This is a research harness.

## Tech Stack

- Python, Flask
- scikit-learn, pandas, numpy
- pytest

## Status

In development. The evasion lab is not built yet.

## Author

Vaishnavi, Computer Engineering student at PVG COET, Pune.
[LinkedIn](https://www.linkedin.com/in/vaishnavi-karande-b79284343)
