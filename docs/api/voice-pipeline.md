# Audio Pipeline

Audio processing pipeline for voice channels. See the [Audio Pipeline Stages guide](../guides/audio-pipeline-stages.md) for usage examples.

## Pipeline

::: roomkit.voice.pipeline.AudioPipeline

::: roomkit.voice.pipeline.AudioPipelineConfig

::: roomkit.voice.AudioFrame

## VAD (Voice Activity Detection)

::: roomkit.voice.pipeline.vad.VADProvider

::: roomkit.voice.pipeline.vad.VADConfig

::: roomkit.voice.pipeline.vad.VADEvent

::: roomkit.voice.pipeline.vad.VADEventType

::: roomkit.voice.pipeline.vad.DenoisedVADProvider

::: roomkit_providers.pipeline.vad.SherpaOnnxVADConfig

::: roomkit_providers.pipeline.vad.SherpaOnnxVADProvider

::: roomkit.voice.pipeline.vad.MockVADProvider

## Acoustic Echo Cancellation

::: roomkit.voice.pipeline.aec.AECProvider

::: roomkit_providers.pipeline.aec.WebRTCAECProvider

::: roomkit_providers.pipeline.aec.SpeexAECProvider

## Automatic Gain Control

::: roomkit.voice.pipeline.agc.AGCConfig

::: roomkit.voice.pipeline.agc.AGCProvider

::: roomkit.voice.pipeline.agc.SimpleAGCProvider

::: roomkit_providers.pipeline.agc.WebRTCAGCProvider

::: roomkit.voice.pipeline.agc.MockAGCProvider

## Denoiser

::: roomkit.voice.pipeline.denoiser.DenoiserProvider

::: roomkit_providers.pipeline.denoiser.AICousticsDenoiserConfig

::: roomkit_providers.pipeline.denoiser.AICousticsDenoiserProvider

::: roomkit_providers.pipeline.denoiser.RNNoiseDenoiserProvider

::: roomkit_providers.pipeline.denoiser.SherpaOnnxDenoiserConfig

::: roomkit_providers.pipeline.denoiser.SherpaOnnxDenoiserProvider

::: roomkit_providers.pipeline.denoiser.WebRTCNoiseSuppressorProvider

::: roomkit.voice.pipeline.denoiser.PlaybackDenoiserProvider

::: roomkit.voice.pipeline.denoiser.MockDenoiserProvider

## Diarization

::: roomkit.voice.pipeline.diarization.DiarizationProvider

::: roomkit.voice.pipeline.diarization.DiarizationResult

::: roomkit.voice.pipeline.diarization.MockDiarizationProvider

::: roomkit_providers.pipeline.diarization.SherpaOnnxDiarizationConfig

::: roomkit_providers.pipeline.diarization.SherpaOnnxDiarizationProvider

## TTS Stream Filters

::: roomkit.voice.tts.TTSStreamFilter

::: roomkit.voice.tts.StripBrackets

::: roomkit.voice.tts.StripEmoji

::: roomkit.voice.tts.StripInternalTags

::: roomkit.voice.tts.StripTechnicalText

## Events & Callbacks

::: roomkit.voice.SpeakerChangeEvent

::: roomkit.voice.BargeInCallback

::: roomkit.voice.AudioReceivedCallback

## Smart Turn

::: roomkit_providers.pipeline.turn.SmartTurnConfig

::: roomkit_providers.pipeline.turn.SmartTurnDetector
