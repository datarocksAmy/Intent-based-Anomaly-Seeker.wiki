## Overview
This package already has a pre-trained/default NLU Engine. <br>
To tailor to our needs, I parsed 80% of our input data ( data.json ) into YAML format with tagged entities for each query. <br>
<br>
Yaml file will look like this for "taxes" intent:
```yaml
---
type: intent
name: taxes
slots:
- name: DATE
  entity: DATE
- name: GPE
  entity: GPE
- name: ORG
  entity: ORG
- name: MONEY
  entity: MONEY
- name: NORP
  entity: NORP
utterances:
- how much will i pay for state taxes [DATE](this year) how different will my state
  taxes be what is my state taxes currently what will my state taxes amount to [DATE](this
  year)
- how much will i pay for state taxes [DATE]([DATE](this year)) how different will
  my state taxes be what is my state taxes currently what will my state taxes amount
  to [DATE]([DATE](this year))
```

Above yaml file will then be parsed into JSON file by using the command:
```
snips-nlu generate-dataset en intent_ngram.yaml > intent_ngram.json
```
The command also enables parsing multiple yaml files into 1 json:
```
snips-nlu generate-dataset en city.yaml searchFlight.yaml > dataset.json
```
This will set the "train" data for customizing Snips NLU Engine.

## Fit Engine
After CLI by snips-nlu generate-dataset, YAML intent + name + slots + utterances will turn into the beautiful JSON structure:
```json
```
This JSON file will be feed into default Snips NLU Engine and returned a customized Engine!