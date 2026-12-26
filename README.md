# Emotion-aware chatbot research

An ELTE research project examining how external emotion-classification signals affect language-model responses. This repository contains experiment records, analysis tables and visualisations, rather than a deployable chatbot.

## Experimental design

The same manually scripted conversation is evaluated under three GPT-4o-mini input configurations:

1. **Label only:** pass the highest-ranked emotion label.
2. **Full vector:** pass the six emotion scores.
3. **Self-detection:** let GPT infer emotion from the conversation without external emotion scores.

The emotion pipeline compares a Hugging Face BERT classifier with IBM Watson Natural Language Understanding. Experiment records track classifier agreement, confidence, generated responses, response length and token usage.

## Example result

In the [achievement-success experiment](Success%20Acheivement%20Exp%203/readme.md), the classifiers agreed on 7 of 25 scripted turns (28%). All three GPT modes used the same input turns; the three runs are not independent classifier samples. The result highlights why a single classifier label should not be treated as ground truth.

[Summary statistics](Success%20Acheivement%20Exp%203/SummaryStatistics.csv) · [Experiment records](Success%20Acheivement%20Exp%203/)

## Scope and limitations

The scenarios are scripted research exercises, not clinical assessments or real-user outcome measurements. Classifier agreement measures consistency, not ground-truth accuracy. Response-text indicators are exploratory and do not establish clinical effectiveness or human-rated response quality.

The repository preserves the original experiment folders and outputs. No deployment or production performance is claimed.
