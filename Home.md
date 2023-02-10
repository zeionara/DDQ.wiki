This wiki contains a description of DDQ project.

The project is using deep neural models to train a `DQN` agent for solving user's task of getting an information about movie tickets. The following section contains description of data used for training agents.

```mermaid
stateDiagram-v2
direction TB

diaact_nl_pairs: dialogue act nl pairs
world_model: world model

classDef corpus stroke:green
classDef vocabulary stroke:red
classDef model stroke:violet

[*] --> goals:::corpus
[*] --> movies:::corpus
[*] --> acts:::vocabulary
[*] --> slots:::vocabulary
[*] --> vocabulary:::vocabulary
[*] --> nlu:::model
[*] --> nlg:::model
[*] --> diaact_nl_pairs

nlu --> world_model:::model
nlg --> world_model
```

# Training data

## Structs

### Knowledge base

A list of movies' attributes stored at `assets/corpus/movies.unix.pkl`. Contains 991 items, for example:

```python
{
    'city': 'hamilton',
    'theater': 'manville 12 plex',
    'zip': '08835',
    'critic_rating': 'good',
    'date': 'tomorrow',
    'state': 'nj',
    'starttime': '10:30am',
    'genre': 'comedy',
    'moviename': 'zootopia'
}
```

### Goals

A list of users' goals (intents) that are used for initializing episodes during training stored at `assets/corpus/goals.unix.pkl`. Contains 128 elements, for example:

```python
{                                                                                                                                         
    "request_slots": {
        "starttime": "UNK",
        "ticket": "UNK"
    },
    "diaact": "request",
    "inform_slots": {
        "date": "tomorrow",
        "moviename": "risen",
        "numberofpeople": "2",
        "theater": "regency commerce 14"
    }
}
```

### Diaglogue act natural language pairs

A list of pairs of user's and system's templated utterances for generating responses during training stored at `assets/corpus/dialogue-act-nl-pairs.json`. The pairs are classified by dialogue act (for example, `inform` or `request`). In total there are 273 pairs, for example:

```json
{
    "request_slots": [], 
    "nl": {
        "agt": "$starttime$ is available.", 
        "usr": "I want to watch at $starttime$."
    }, 
    "inform_slots": [
        "starttime"
    ]
}, 
```

## Vocabularies

### Dialogue acts

List of dialogue acts is provided in the file `assets/corpus/dialogue-act-set.txt`:

```
request
inform
confirm_question
confirm_answer
greeting
closing
multiple_choice
thanks
welcome
deny
not_sure
```

### Slots

List of slots is provided in the file `assets/corpus/slot-set.txt`:

```
actor
actress *
city
closing *
critic_rating
date
description
distanceconstraints
genre
greeting
implicit_value *
movie_series *
moviename
mpaa_rating
numberofpeople
numberofkids
taskcomplete *
other
price
seating *
starttime
state
theater
theater_chain
video_format
zip
result *
ticket *
mc_list *
```

Allowed values for each slots are given in the file `vocabulary.unix.pkl`. In total there are 20 slots in this dictionary (which are the same as slots in the list above except items marked with star:

1. actor: 2 possible values (for example: `ryan reynolds` or `tina fey`)
1. city: 89 possible values (for example: `hamilton` or `manville`)
1. critic_rating: 22 possible values (for example: `good` or `84 percent`)
1. date: 70 possible values (for example: `tomorrow` or `this weekend`)
1. description: 10 possible values (for example: `is still playing in theaters` or `violence`)
1. distanceconstraints: 36 possible values (for example: `closest` or `visalia`)
1. genre: 31 possible values (for example: `comedy` or `comedies`)
1. greeting: 11 possible values (for example: `hey` or `hello`)
1. moviename: 118 possible values (for example: `zootopia` or `whiskey tango foxtrot`)
1. mpaa_rating: 6 possible values (for example: `pg` or `rated pg`)
1. numberofkids: 4 possible values (for example: `two` or `2`)
1. numberofpeople: 16 possible values (for example: `2` or `5`)
1. other: 88 possible values (for example: `not available` or `movie assistant number`)
1. price: 5 possible values (for example: `$20` or `$10`)
1. starttime: 343 possible values (for example: `10:30am` or `11:10am`)
1. state: 40 possible values (for example: `nj` or `washington`)
1. theater: 244 possible values (for example: `manville 12 plex` or `amc dine-in theatres bridgewater 7`)
1. theater_chain: 18 possible values (for example: `regal meridian` or `amc`)
1. video_format: 9 possible values (for example: `3d` or `standard`)
1. zip: 36 possible values (for example: `08835` or `08807`)

In total there are 1198 values provided for all slots if we sum up the quantities.

## Models

### NLG

Nlg model is used to convert sampled actions to natural language. In most cases it uses a lits of predefined `nl pairs`, but when there is no matching pair with needed `dialog act` and list of `inform` and `request` slots, it uses an `LSTM` model with `tanh` before output gate.

To put `dialog act` and `slots` to the lstm cell they are one-hot encoded and one-hot encoded words are passed as well (looks like there is just one word `s_o_s`).

### NLU

Nlu model can be used for generating actions from raw text. It works by annotating agent's text with `BIO` slot tags (the `dialog act` is hard-coded to be `inform`) using `lstm` or `bilstm` model and then converting result to an `action` object.

### World model

World model can be used by `dialog manager` instead of `user model`. It consists of three layers:

1. (Input) linear layer to project `agent act` and `state` (state somehow depends on the dialog act and slots);
1. Non-linearity (`tanh`);
1. (Output) linear layer to project output from the previous layer to `reward`, `term` (whether dialog finished or not) and `user action`.
