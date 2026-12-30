# TalkTiles

Building AI course project

## Summary

TalkTiles is a picture-based communication app for children in Swedish adapted compulsory school (anpassad grundskola). AI suggests the next symbol based on the child's own choices and the situation, so the child can express needs and feelings faster.

## Background

Some children cannot easily say what they want, feel or need. Many use augmentative and alternative communication (AAC), for example picture cards or speech devices. In the 2025/26 school year, [1.65% of pupils in compulsory education in Sweden](https://www.spsm.se/contentassets/eee116b6c68846ab946c889a9df0fdaa/grundkurs-for-anpassade-skolformer.pdf) attended the adapted compulsory school. Not all of them have communication difficulties, and some children with such difficulties attend other schools.

Problems this idea addresses:

* Finding the right picture among hundreds takes time and effort, and the child may give up.
* Fixed picture boards do not adapt to the child or the situation.
* New staff and classmates may not understand how the child communicates.
* Frustration can grow when a child is not understood.

My motivation is that every child should be able to make their voice heard and take part in school, play and decisions about their own day.

## How is it used?

The child uses TalkTiles on a tablet in the classroom, at lunch, during breaks and at home.

1. The screen shows a small number of large pictures, such as *I want*, *I feel*, *help* and *stop*.
2. The child taps a picture.
3. The app suggests the most likely next pictures.
4. The finished sentence is shown and read aloud.

```mermaid
flowchart LR
    A[Child taps a picture] --> B[AI ranks the next pictures]
    B --> C[Child chooses]
    C --> B
    C --> D[Sentence is spoken aloud]
```

The users and the people affected are:

* **Children**, who need a calm and predictable design. Core pictures such as *help*, *stop* and *no* always stay in the same place.
* **Teachers and pupil assistants**, who add words and set up the boards.
* **Parents and guardians**, who decide about consent and can see and delete data.
* **Speech and language therapists and special education teachers**, who help choose vocabulary and follow up.
* **Classmates**, who get an easier way to talk with the child.

The child always chooses. The AI only suggests and never speaks on its own.

## Data sources and AI methods

| Data | Source | Purpose |
| ---- | ------ | ------- |
| Picture symbols | [ARASAAC](https://arasaac.org/) | The pictures on the screen |
| Starting sentences | Written together with teachers and therapists | Suggestions before the app knows the child |
| Picture choices and situation chosen by an adult (e.g. lunch) | Collected in the app, only with consent | Personal suggestions |
| Speech audio | Built-in text-to-speech on the tablet | Reading sentences aloud |

AI techniques:

* **Next-symbol prediction** with a simple Markov model (bigram). It works with little data and is easy to explain.
* **Naive Bayes** as a later step, to combine the previous picture with the situation.
* **Text-to-speech** using an existing service.

### Demo

This small prototype counts which symbol usually follows another. The example sentences are invented and contain no data from real children.

```python
from collections import Counter, defaultdict

# Invented example sentences, not data from real children
sentences = [
    "I want water",
    "I want water",
    "I want food",
    "I want play",
    "I feel sad",
    "I feel tired",
    "I feel tired",
    "help me please",
]

model = defaultdict(Counter)

for sentence in sentences:
    words = ["<start>"] + sentence.split()
    for previous, current in zip(words, words[1:]):
        model[previous][current] += 1

def suggest(previous, n=3):
    return [word for word, count in model.get(previous, Counter()).most_common(n)]

for word in ["<start>", "I", "want", "feel"]:
    print(word, "->", suggest(word))
```

## Challenges

TalkTiles does **not** replace teachers, therapists or human contact, and it does not diagnose anything or read the child's mind.

* **Privacy:** Data about children is very sensitive. The app must follow GDPR, collect as little as possible and preferably keep data on the device.
* **Wrong suggestions:** The model may push the child towards words used often before. All words must remain easy to reach.
* **Individual needs:** Children differ in vision, motor skills and understanding. One design will not fit everyone.
* **Consent:** The child should be involved in a way they understand, not only the guardians.
* **Safety:** A child must have other ways to ask for help if the tablet is broken or out of battery.
* **Evidence:** The idea has not yet been tested with children or experts.

## What next?

* Interview teachers, speech and language therapists and families.
* Make a paper prototype and test it before building the app.
* Run a small pilot with consent and measure whether children can express themselves faster and with less frustration.
* Add Swedish and families' home languages.

To move on I would need help from a special education teacher, a speech and language therapist, an app developer and a data protection expert.

## Acknowledgments

* The [Building AI](https://buildingai.elementsofai.com/) course by Reaktor and the University of Helsinki, including the README template.
* Pictographic symbols planned for use: author Sergio Palao, origin [ARASAAC](https://arasaac.org/), owner Government of Aragón, license [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/). This license does not allow commercial use.