# Erin Krasniqi

I try to build tests that AI can't game. So far the AI keeps winning, and the reasons are the interesting part.

I'm an electrical engineering student at RIT Kosovo. I study how AI systems tackle physics problems and contribute to open-source tools for machine learning, tracing and testing.

[Working paper](https://doi.org/10.5281/zenodo.24440810) · [Open-source contributions](https://github.com/search?q=author%3Adlowzzxx+is%3Apr+is%3Amerged+-user%3Adlowzzxx&type=pullrequests) · [ORCID](https://orcid.org/0009-0008-0051-4163) · [X](https://x.com/KrasniqiErin)

## What if the model has to choose the question?

In **[Who Writes the Answer Key?](https://github.com/dlowzzxx/who-writes-the-answer-key)**, a model gets a physics paper and no question. I compared its work with results that other researchers published later.

What counts as a miss? A model can work out a result in its files and leave it out of its final claims. It can also miss the question entirely. Both get the same score if you only check the final answer. The paper traces where the two paths diverge.

[Read the November revision](https://doi.org/10.5281/zenodo.24440810) · [See why roughly 48 rounds of benchmark design fell short](https://doi.org/10.5281/zenodo.23579090)

## A debugging puzzle from Hugging Face

A tokenizer knows `a` and `b`. Its JSON says to split on one or more spaces and discard them. The regex backend is enabled. After loading the file, encoding this input throws an error.

```text
input      "a    b"
expected   [0, 1]
```

<details>
<summary><strong>Where would you look first?</strong></summary>

The JSON loader always called `Split::native`. The build had regex support, but that constructor bypassed it. The fix uses `Split::new` when the backend is enabled and keeps the native path for builds without it.

The regression test loads the JSON and checks the actual token IDs. A test that built the splitter directly would have missed the bug.

[Read the merged Rust patch and test in Tokenizers #2547](https://github.com/huggingface/tokenizers/pull/2547/files)

</details>

## More fixes that landed upstream

| Project | What went wrong |
| --- | --- |
| [OpenTelemetry GenAI](https://github.com/open-telemetry/opentelemetry-python-genai/pull/670) | Retrieval traces lacked document relevance scores. The fix records them, including a valid `0`. |
| [fsspec](https://github.com/fsspec/filesystem_spec/pull/2409) | Deleting a file during a directory listing could raise `KeyError` between two metadata reads. |
| [Appium](https://github.com/appium/appium/pull/23217) | A plugin could fail after creating a session, leaving it running without giving the client an ID to close it. |

[Browse all merged PRs](https://github.com/search?q=author%3Adlowzzxx+is%3Apr+is%3Amerged+-user%3Adlowzzxx&type=pullrequests) · Codex wrote most of the code. I pick the issues, scope the changes and see them through review.

## Try a physics experiment

- **[Artemis II](https://artemis-ii-orbital-sim.vercel.app)** — Change a burn by 5 m/s and follow the paths around the Moon. [Source](https://github.com/dlowzzxx/artemis-ii-orbital-sim)
- **[KeplerLab](https://kepler-lab.vercel.app)** — See where a physics-informed neural network stops tracking an orbit accurately. [Source](https://github.com/dlowzzxx/KeplerLab)
- **[NOETHER](https://noether-intuition-lab.aanisakrasniqi.chatgpt.site)** — Turn a physics intuition into a prediction you can test. [Source](https://github.com/dlowzzxx/NOETHER)
