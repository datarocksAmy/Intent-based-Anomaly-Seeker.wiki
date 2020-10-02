## Overview
This package already has a pre-trained/default NLU Engine. <br>
To tailor to our needs, I parsed 80% of our input data ( data.json ) into YAML format with tagged entities for each query. <br>

## Some Alteration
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
{
...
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
        {
          "data": [
            {
              "text": "that wrong that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "a negative i meant"
            }
          ]
        },
        {
          "data": [
            {
              "text": "dont do that i"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that one thats not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "gotta say no no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "would be no you"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not true not at"
            }
          ]
        },
        {
          "data": [
            {
              "text": "isnt the right answer"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not correct that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no that is not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "think so its a"
            }
          ]
        },
        {
          "data": [
            {
              "text": "wrong that isnt the"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is proper no good"
            }
          ]
        },
        {
          "data": [
            {
              "text": "a hard no from"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no thats not it"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that is not right"
            }
          ]
        },
        {
          "data": [
            {
              "text": "right that is untrue"
            }
          ]
        },
        {
          "data": [
            {
              "text": "am afraid that that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "fake hell nah no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not true its false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "sure i dont think"
            }
          ]
        },
        {
          "data": [
            {
              "text": "would say it is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "be terrible thats inaccurate"
            }
          ]
        },
        {
          "data": [
            {
              "text": "to be false it"
            }
          ]
        },
        {
          "data": [
            {
              "text": "it no that isnt"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no thats incorrect thats"
            }
          ]
        },
        {
          "data": [
            {
              "text": "do that no that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "do not think that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "for sure thats definitely"
            }
          ]
        },
        {
          "data": [
            {
              "text": "wrong thats a hard"
            }
          ]
        },
        {
          "data": [
            {
              "text": "correct that is incorrect"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not that definitely not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "true nope not it"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is untrue i disagree"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no i think not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "answer to that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "false it is no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that is invalid i"
            }
          ]
        },
        {
          "data": [
            {
              "text": "false nope thats false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not that would be"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not the case no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "false statement i do"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is erroneous no thats"
            }
          ]
        },
        {
          "data": [
            {
              "text": "be false that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no from me no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "for sure nope no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "completely false thats incorrect"
            }
          ]
        },
        {
          "data": [
            {
              "text": "case no that isnt"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no that cant be"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is wrong that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "correct that is not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "definitely false nope thats"
            }
          ]
        },
        {
          "data": [
            {
              "text": "wrong answer not right"
            }
          ]
        },
        {
          "data": [
            {
              "text": "answer i dont think"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is a completely false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no that is not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "statement incorrect it is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "it is false i"
            }
          ]
        },
        {
          "data": [
            {
              "text": "say no the statement"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that is fake hell"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that would be false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "to that is no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "factual no that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "right false for sure"
            }
          ]
        },
        {
          "data": [
            {
              "text": "true thats a negatory"
            }
          ]
        },
        {
          "data": [
            {
              "text": "statement is definitely false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "it that is most"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is incorrect thats wrong"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no that is my"
            }
          ]
        },
        {
          "data": [
            {
              "text": "believe that that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "isnt the case no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "correct that would be"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is not right false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "i must say no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "thats not correct thats"
            }
          ]
        },
        {
          "data": [
            {
              "text": "at all that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is not correct i"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that that is not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "say it is a"
            }
          ]
        },
        {
          "data": [
            {
              "text": "the answer is false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "false thats not right"
            }
          ]
        },
        {
          "data": [
            {
              "text": "be right that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "the statement is false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no thats not right"
            }
          ]
        },
        {
          "data": [
            {
              "text": "like that no no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "right that isnt right"
            }
          ]
        },
        {
          "data": [
            {
              "text": "wrong no that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not right that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "a no i think"
            }
          ]
        },
        {
          "data": [
            {
              "text": "wrong thats not correct"
            }
          ]
        },
        {
          "data": [
            {
              "text": "is certainly a false"
            }
          ]
        },
        {
          "data": [
            {
              "text": "all that is overwhelmingly"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no thats wrong no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not correct i do"
            }
          ]
        },
        {
          "data": [
            {
              "text": "think thats false i"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that is a completely"
            }
          ]
        },
        {
          "data": [
            {
              "text": "way in heck that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "information is wrong that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "no no way oh"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not true that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "said is wrong thats"
            }
          ]
        },
        {
          "data": [
            {
              "text": "thats incorrect thats totally"
            }
          ]
        },
        {
          "data": [
            {
              "text": "completely false statement that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "right thats not correct"
            }
          ]
        },
        {
          "data": [
            {
              "text": "say the answer to"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that is not right"
            }
          ]
        },
        {
          "data": [
            {
              "text": "incorrect nope thats not"
            }
          ]
        },
        {
          "data": [
            {
              "text": "thats not true that"
            }
          ]
        },
        {
          "data": [
            {
              "text": "just said is wrong"
            }
          ]
        },
        {
          "data": [
            {
              "text": "be false it seems"
            }
          ]
        },
        {
          "data": [
            {
              "text": "it is very much"
            }
          ]
        },
        {
          "data": [
            {
              "text": "thats not it no"
            }
          ]
        },
        {
          "data": [
            {
              "text": "false that has to"
            }
          ]
        },
        {
          "data": [
            {
              "text": "i do not think"
            }
          ]
        },
        {
          "data": [
            {
              "text": "invalid i would prefer"
            }
          ]
        },
        {
          "data": [
            {
              "text": "incorrect it is certainly"
            }
          ]
        },
        {
          "data": [
            {
              "text": "saying no that is"
            }
          ]
        },
        {
          "data": [
            {
              "text": "that is not the"
            }
          ]
        },
        {
          "data": [
            {
              "text": "not that one thats"
            }
          ]
        },
        {
          "data": [
            {
              "text": "be a no nada"
            }
          ]
        }
      ]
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

