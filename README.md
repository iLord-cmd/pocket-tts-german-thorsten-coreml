# Pocket TTS German for Core ML, with the Thorsten voice

A German text-to-speech pack for iPhone and Mac, made for use with [FluidAudio](https://github.com/FluidInference/FluidAudio). The files are in the [releases](../../releases). A release has no folders, so `--` in a file name stands for `/`.

## Where it comes from

- **Model:** [Pocket TTS](https://huggingface.co/kyutai/pocket-tts-without-voice-cloning) by Kyutai, German, revision `1e08e6a23401048648a9fdcfde2f89348215c2a7`. CC BY 4.0.
- **Core ML version:** [pocket-tts-coreml](https://huggingface.co/FluidInference/pocket-tts-coreml) by FluidInference, `v2.1/german`. CC BY 4.0.
- **Voice:** [Thorsten-Voice](https://huggingface.co/datasets/Thorsten-Voice/TV-44kHz-Full) by Thorsten Müller, dataset 2022.10, neutral. CC0.

## What was changed

- The weights of FluidInference's Core ML pack were replaced with those of the Kyutai revision above.
- The weights were reduced to 8 bits.
- The voice `thorsten` was added. The pack's other voices and its voice encoder were left out, so it can't imitate voices.

Kyutai, FluidInference and Thorsten Müller did not make or endorse this version.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please keep the credits above when you pass it on.
