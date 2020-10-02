## Overview
This package already has a pre-trained/default NLU Engine. <br>
To tailor to our needs, I parsed 80% of our input data ( data.json ) into YAML format with tagged entities for each query. <br>

## Common Phrases
Before adding customized terms into the NLU Engine, 80% of each intent is extracted through 4-gram to find the most common sentences.
<br>

## YAML Alteration
YAML file follows a certain structure and has some preserved words such as "no" and "yes". <br>
We have both of those cases as part of our "Intents". <br>
So I added a "_" in front of those 2 intents to prevent parsing error. <br>
I have also remove punctuations, replace certain characters into words `(% -> percent)` to avoid the same issue.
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
{...
    "PERCENT": {
      "automatically_extensible": true,
      "data": [],
      "matching_strictness": 1.0,
      "use_synonyms": true
    },
    "PERSON": {
      "automatically_extensible": true,
      "data": [],
      "matching_strictness": 1.0,
      "use_synonyms": true
    },
    "PRODUCT": {
      "automatically_extensible": true,
      "data": [],
      "matching_strictness": 1.0,
      "use_synonyms": true
    },
    "QUANTITY": {
      "automatically_extensible": true,
      "data": [],
      "matching_strictness": 1.0,
      "use_synonyms": true
    },
    "TIME": {
      "automatically_extensible": true,
      "data": [],
      "matching_strictness": 1.0,
      "use_synonyms": true
    }
  },
  "intents": {
    "_": {
      "utterances": [
        {...
    },
    "accept_reservations": {
      "utterances": [
        {
          "data": [
            {
              "entity": "ORG",
              "slot_name": "ORG",
              "text": "michaels"
            },
            {
              "text": " can i make"
            }
          ]
        },
        {
          "data": [
            {
              "entity": "ORG",
              "slot_name": "ORG",
              "text": "shack"
            },
            ...
}
```
This JSON file will be feed into default Snips NLU Engine and returned a customized Engine!

## Generate Intent Name / Probability
Original queries are passed through customized Snips NLU Engine we generated in the previous step to obtain 2 new info:
- `Intent Name`: Predicted intent class
- `Intent Probability`: Likelihood of the predicted intent class

<br>

Idea here is to identify queries with different original intent and predicted intent class - since outliers will be tagged with an intent that is not meant to be.

<br>

Let's take this query for an example again:
```
find the outliers!
```

The original intent is:
```
translate
```

With the Snips NLU Engine, it thinks the intent should be - with probability:
```
find_phone - 0.950931
```

## Outliers, eh?
Through the new predicted intent and probability, outliers are found by the following definition:
- _Original Intent Name not the same as the Predicted Intent_ -> Original tag misclassified. Predicted one might be more true.
- _Intent Probability -> Likelihood that Predicted Intent is correct_. Threshold is set to **90%**.

The engine still needs to be further tuned - there are decent amount of FP. <br>
If intention has a close meaning to each other such as "what_is_your_name" v.s. "user_name", the engine will pick up on the second intent since it has a "name" keyword in it as well. <br>
It's also likely caused by the ngram - 4 most common phrases within a sentence - that swing the engine to look for a different intent. <br>

Part of the output looks something like this:
```json
{
    ],
    "what_are_your_hobbies": [
        "any hobbies"
    ],
    "translate": [
        "find the outliers!"
    ],
    "calculator": [
        "can you multiply 45 by 23"
    ],
    "who_do_you_work_for": [
        "who is your employeer",
        "you work for who",
        "your boss is who",
        "are you now working for me",
        "are you working for me",
        "are you employed by me",
        "who do you report to"
    ],
}
```
## Future Work
- Improve intent YAML file with more precise entity tagging.
- Add more natural language sentences.