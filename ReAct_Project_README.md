# ReAct: Synergizing Reasoning and Acting in Language Models

A research review and small Python demonstration of **ReAct**, the framework introduced by [Yao et al.](https://arxiv.org/abs/2210.03629). This project includes a Jupyter notebook, a course paper, and a recorded presentation by Manisha Chintakindi.

## What the project explores

ReAct alternates between a reasoning step, an action, and feedback from the environment:

```text
Thought → Action → Observation → repeat until Finish
```

The notebook makes that sequence visible in two question-answering examples. It implements a small local knowledge base and three actions:

| Action | Role in the demonstration |
| --- | --- |
| `Search[title]` | Open a matching entry in the local knowledge base. |
| `Lookup[term]` | Find a sentence containing a term in the current entry. |
| `Finish[answer]` | Submit the answer and end the run. |

The `react()` loop prints each thought, action, and observation. A scripted `fake_llm()` supplies the next thought and action for each supported question. This makes the example easy to follow and run without an API key.

## Demonstrated examples

1. **Which magazine started first: Arthur's Magazine or First for Women?** The notebook searches both entries and answers **Arthur's Magazine**.
2. **Who was Milhouse in *The Simpsons* named after?** The notebook searches the Milhouse entry, looks up “named after,” and answers **Richard Nixon**.

The notebook also shows a hand-written, incorrect reasoning-only guess beside the first ReAct trace. That illustration is not a measured comparison between models.

## Research analysis and proposed extension

The accompanying paper reviews ReAct's findings and discusses failure cases such as repeated actions, unhelpful searches, and unsupported answers. It proposes an extension called **ReAct-SC** with three ideas:

- **Grounded voting:** sample multiple trajectories and give more weight to answers supported by retrieved text.
- **Loop breaker:** detect repeated thoughts or actions and redirect or stop the run.
- **Search recovery:** retry a failed search using suggested similar titles.

The paper reports a small **eight-question toy simulation** of voting and its additional model-call cost. The simulation is separate from the shared notebook; its code is not included here. The loop breaker and search recovery are proposals, not implemented notebook features. The notebook does not reproduce the original paper's benchmark results.

## Files

| File | Contents |
| --- | --- |
| [Jupyter notebook](Manisha%27s%20ReAct%20Synergizing%20Reasoning%20and%20Acting%20in%20Language%20Models.ipynb) | Executable Python demonstration and examples. |
| [Course paper](ReAct_Paper.docx) | Literature review, proposed extension, and reported toy simulation. |
| [Recorded presentation](React%20Presenation%20Zoom%20.mov) | Recorded project presentation. |

## Run the notebook

Open the `.ipynb` file in Jupyter Notebook or Google Colab and choose **Run All**. For a local Jupyter installation:

```bash
python -m pip install notebook
jupyter notebook "Manisha's ReAct Synergizing Reasoning and Acting in Language Models.ipynb"
```

The notebook code uses Python's standard library and a hard-coded local knowledge base. It does not call a live language model or Wikipedia, and the two scripted questions are the supported examples. A real-model implementation and evaluation on larger datasets are future work.

## Reference

Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. *ReAct: Synergizing Reasoning and Acting in Language Models*. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629). The ReAct framework and original benchmark findings belong to the paper's authors; the educational demonstration and accompanying analysis are this project's contributions.
