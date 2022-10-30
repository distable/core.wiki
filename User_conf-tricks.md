The user configuration is python code, so we can do some fun things.

# Random default prompts
Prompts will default to a random selection:

```python
prompts = [
    "Beautiful painting of an ultra contorted landscape by Keg Gutrowski and Dalviador Salami. airbrushed, 70s prog rock album cover, psychedelic, elaborate, complex",
    "A kawaii alien monster horror by Dalviador Salami, inspirationalism, surrealism, horrorealism",
    "A really crazy and weird art piece by Dalviador Salami and Capisso",
    "Inside a strange contorted psychedelic cave with distance and horizon, airbrushed art, impressionism"
]

defaults.sd1111.txt2img = dict(
    prompt=lambda: random.choice(prompts)
)
```