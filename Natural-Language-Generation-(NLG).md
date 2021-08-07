A challenge for any Voice Assistant is being able to generate reliable human output. Some string juggling or a simple templating system might seem enough, but this breaks rapidly: "You have 1 notification pending" versus "You have 2 notifications pending", and English is a pretty simple language in this regard. Take for example Spanish were the language embeds information about gender, saying "Alice/John is the next one" changes on gender: for Alice it would be "Alice es la siguiente" meanwhile for John it would be "John es el siguiente", notice the el/la. And this can go worse, in English we differentiate whether there's just one: "Apple" versus when there are multiple "Apples", some languages have three forms: for one, for few, for many.

As you see you can't really simplify language and there's going to be a lot of variables needed to take into account, different for each language (and dependant on situations).

## Project Fluent

Mozilla, diagnosed this and as part of their labour made [Project fluent](https://projectfluent.org/). Project fluent is a templating system that gives you enough flexibility to construct phrases respecting each language rules, it also has some nice extras like being able to structure translations and having "variables". They arelady have implementations for Rust, Python and Javascript, and there are already some unofficial ones for .Net, Lua, Dart...

## Lily's implementation

On top of standard Project Fluent, Lily builds upon if with some custom features:

* Fallback: If a translation is missing in some language, instead of  saying directly "SKILL_WELCOME" when saying hello, use another language, as this can have better chances of being understood. The way we apply this right now is using English as a fallback, English is understood by a big part of the population, so it makes sense as a fallback. As a final fallback, we will use the translation identifier given.

* Multiple languages: One feature that Lily has is the ability to work with multiple languages at the same time. This is taken into account too.

* Aggregation: Files are stored into a folde with an ISO code with the language and country: 'en-US' 'en-GB' 'es-ES'... There's no more structure inside it, any files will be loaded and treated as part of the translation. They don't even need to have the save names or number of them across different folders.

* Multiple selections: It is the case that some text may have multiple possibilities, whether that is an skill having several utterances, or some answers having different possibilities. We use the attribute system of Project Fluent to group several phrases: 

```
translation = "A translation"
.alternative_1 = "Another"
.alternative_2 = "Another one"
```

Depeneding on the context they can be can be accessed one at random or all of them at the same time.

### Classes

The translation part is written in Python, since it is expected to be used by the skills when we split them from the core process. This also means that each skill will be responsible for their own translations.

Everything mentioned here is in `resources/python/lily_ext/__init__.py`.

`translate_all` and `translate` are the functions used to ask for translations, they access the "locale" stored in the context dictionary (that is the language we are translating to) and they also access some `Transpack` (a collection of translations in all the languages activated in the running system + fallback) stored in global memory for the current skill.

`translate_all` will return all alternatives of a translation while `translate` will return a random one if there's more than one.

## Example

This examples is taken from the default skill in Lily. Can be seen at [https://github.com/sheosi/lily/blob/master/resources/skills/default](https://github.com/sheosi/lily/blob/master/resources/skills/default).

In order to generate a phrase saying hello in the default  we have this in a file called 'translations/en-US/translations.ftl':

```
say_hello_i18n = Hello, dear
    .a_1 = Hello, my dear
```

Both 'Hello, dear' and 'Hello, my dear are alternatives this is the code used to call them:

```python
@action(name="base_answers")
class BaseAnswers:
    def trigger_action(self, context):
        name = context["intent"]["name"]
        if name == "say_hello":
            return answer(translate("say_hello_i18n", context), context)
```

Here we are defining `BaseAnswers` as an action which can be registered to answer when an utterance (defined in the skill file) is defined.

As you, see we are passing to `translate` the current context and we are putting the formatted string into an answer which is returned to be sent to the client.