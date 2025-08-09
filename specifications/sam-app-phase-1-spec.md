# "Sam App": My Personal Utilities App

## Executive Summary

I want to create an app just for myself that I can role bespoke custom utilities/features to for my own use. I would like it to be something I can install on my iphone or run on my mac.

For the first phase, we will ONLY attempt to establish a solid foundation, without worrying about adding any features. However, I will enumerate examples of features here so that we can have them in mind when making decisions about how to lay the foundation.

## Requirements

- Installable on iPhone and Mac (with thorough instructions for doing so in a docs page on installation)
- Clear organization in code design with clarity on where we will install different clients we might use to interact with other products/services (e.g. OpenAI, Anthropic, Spotify, Github, etc.)
- Ability to write directly to a file folder in my icloud drive (e.g. to modify a file in my obsidian vault dir).
- Frontend should be written in Typescript and React Native. with MaterialUI (or something similar if there is a better option nowadays)
- backend should be written in Typescript as well, unless for some reason that would be problematic, in which case we should use Python.

## Example Future Features

- Integrate with my obsidian vault to let me trigger simple actions to it (e.g. save a note via a simple interface)
- Allow me to run a report on my spotify usage
