# 🎛️ fleet-rave-connector

**Bridge between fleet MIDI and RAVE — real-time neural audio synthesis (VST plugin).**

RAVE (Realtime Audio Variational autoEncoder) is a neural synthesizer
that runs as a VST plugin in any DAW. This connector sends our MIDI
to RAVE for neural audio synthesis at sub-10ms latency.

## Chain
```
Our MIDI → MIDI CC → RAVE VST → Neural audio output
```

## Ensign: Wave — Fleet Neural Synthesis Officer
Summon: `/ensign wave render file.mid --synth rave`
