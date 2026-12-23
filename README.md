# awesome-pipecat


## Beginner (you know it when you're)
1. https://docs.pipecat.ai/pipecat/get-started/quickstart
2. START HERE IF YOU DON'T KNOW ANYTHING AND WHAT TO GAIN CONFIDENCE;
https://docs.pipecat.ai/pipecat/learn/overview


## Repos
• Pipecat Labs & Benchmarks. Research releases and open evaluations from the core team, including open-weights models like PhoneLLM Alpha 2 and standardized latency/accuracy benchmarks (PhoneBench).



## Good reads
1. https://docs.pipecat.ai/pipecat/learn/overview

https://flows.pipecat.ai/

## Good videos
1. Official channel https://www.youtube.com/@DailyHQ/

## Examples

1. https://github.com/pipecat-ai/pipecat-examples
2. https://docs.pipecat.ai/pipecat/flows/examples Pipecat Flows. A structured conversation framework (available both declaratively via YAML/JSON and programmatically in Python) for building deterministic, multi-step state machines and branching workflows.


## Telemetry

|Name|Descrition|Link||
|---|---|---|---|
|[https://github.com/pipecat-ai/tail](https://docs.pipecat.ai/api-reference/server/services/analytics/finchvox)|seriously good|||
|https://github.com/pipecat-ai/tail||||
|Whisker|s|[no longer working]||

## Advance stuff only.


Developer Tools & Observability

• Whisker. A real-time visual debugger specifically built for inspecting Pipecat pipelines, frames, and processors.
• Tail. A terminal-based dashboard for monitoring active Pipecat sessions and logs.
• Pipecat Claude Code Skills. Official agentic plugins (pipecat-ai/skills) for Claude Code that help scaffold new bots, set up Context Hub MCP servers, and manage deployments.
• Telemetry & Tracing. Native support for OpenTelemetry and Sentry to trace turn-by-turn latency, STT/LLM/TTS execution, and tool calls.




others


1. Finchvox (Best for Local Dev & Open-Source Replay)

Finchvox is a local session replay tool built specifically for Pipecat.
• Unified Timeline. Scrubbing through the conversation audio highlights the exact OpenTelemetry spans, logs, latency spikes, and interruptions happening at that second.
• Setup. Install finchvox and pipecat-ai[tracing], place FinchvoxProcessor() right after transport.output(), and run finchvox start to open the local UI.

2. Roark (Best for Production & Hosted Replay)

Roark provides a managed post-call player that anchors events to exact millisecond offsets in your audio.
• Exact Event Offsets. Captures stereo audio alongside transcripts, turn start/stop timestamps, and every executed tool call with its arguments and outputs.
• Setup. Install pipecat-roark, add RoarkObserver to your worker, and place roark.audio_processor after transport.output(). (Note: check version compatibility if you are on Pipecat 1.19+, as older releases targeted 0.0.x.)
