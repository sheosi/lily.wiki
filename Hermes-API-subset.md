One need any voice assistant has is being able to do things, and for that we need plug-ins, skills, as they are called in this realm. Lily already has a skill system, but it's loaded on the same process and only accepts Python. Having skills that are independent from each other has many features: better sandboxing, multiprocess, language-agnoticism, easier deployment of complex systems (with containers), and so, they are the path forward.

While a new protocol is desirable and being compatible with Hermes skills (Snips/Rhasspy) is a good idea. So Lily is going to implement a subset of the Hermes protocol for it to be compatible with existing skills:

Also a message can be Input (if sent to the skill) or Output (if sent from the skill):

[TTS](https://rhasspy.readthedocs.io/en/latest/reference/#text-to-speech):
* `hermes/tts/say` (Output) *[In progress]*: Speak a phrase

[NLU](https://rhasspy.readthedocs.io/en/latest/reference/#natural-language-understanding):
* `hermes/intent/<intentName>` (Input) *[To be done]*: Will be called when a registered intent is called by the user


It is very restricted now, but will be expanded as more skills are supported through this interface.