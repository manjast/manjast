# Stefan Manja

I build internal AI systems for enterprise workflows. The kind that hold up after the demo ends. 

Most of my work is private or internal. Selected artifacts are shared here.

- [stefanmanja.com](https://stefanmanja.com)
- [agentic-development-playbook](https://github.com/manjast/agentic-development-playbook)
- [model-swap-check](https://github.com/manjast/model-swap-check)
- [hard-case-check](https://github.com/manjast/hard-case-check)

## Selected upstream contributions

- [OpenLIT](https://github.com/openlit/openlit/pull/1874): Fixed missing duration metrics for failed non-streaming Ollama calls in the Python SDK.
- [Oh My Pi](https://github.com/can1357/oh-my-pi/pull/17275): Made GitHub URL reads distinguish merged pull requests from those closed without merging.
- [Narwhals](https://github.com/narwhals-dev/narwhals/pull/4303): Kept nulls from turning into the strings "None" and "nan" when `from_dict`, `from_dicts` and `from_numpy` apply a `String` schema on pandas before 3.0. Also added test helpers for [time-zone-aware](https://github.com/narwhals-dev/narwhals/pull/4339) and [exact nanosecond](https://github.com/narwhals-dev/narwhals/pull/4346) timestamps; with the time-zone helper, seven DuckDB test cases previously marked as expected failures now pass.
- [MTEB](https://github.com/embeddings-benchmark/mteb/pull/6343): Added strict-tie versions of two ARO image-text tasks, where a model that returns the same vector for every input scored 100%. Also [corrected the script labels](https://github.com/embeddings-benchmark/mteb/pull/6508) of Serbian subsets that were marked as Cyrillic only but contain a lot of Latin-script text.
