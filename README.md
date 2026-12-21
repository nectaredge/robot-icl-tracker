# Robot in-context learning tracker

A reference list of research on robots that learn a task from a demonstration supplied at run time, without retraining the model, and on how that demonstration is chosen.

The question behind it: a robot policy is given one or a few demonstrations of a new task in its context, and its weights stay as they were. Does it then do the task? And when there are many demonstrations to choose from, which one should it be given?

This is version 1, dated 21 December 2026. It lists 126 papers posted to arXiv between October 2022 and December 2026.

## What is here

| File | What it holds |
|---|---|
| [papers.md](papers.md) | Every paper, grouped by approach, with the date, whether the weights stay fixed, where it was evaluated, and one line on what it does. |
| [measurements.md](measurements.md) | 96 published figures from papers about run-time use, each quoted word for word from the abstract. |
| [selection.md](selection.md) | 20 papers that compare ways of choosing the demonstration or the data, and 9 results that are negative or null. |
| [data/papers.json](data/papers.json) | The same records in a form a program can read. |
| [CHANGELOG.md](CHANGELOG.md) | What changed and when. |

## How to read it

- **Everything is taken from arXiv listings and abstracts.** Titles and dates come from the arXiv API. Descriptions are written from the abstract. Figures are quoted, never paraphrased, and each quote was checked by program against the abstract text. The full papers were not read for this version, so a detail that only appears in the body of a paper is not here yet.
- **An abstract is the authors' own summary.** It usually reports what worked. Treat the measurement table as a list of claims with their sources and not as a ranking.
- **Figures are not comparable across papers.** Tasks, robots, numbers of trials and baselines all differ.
- **"Weights fixed?" is the column that matters most.** Many papers use the words retrieval, memory or in-context for methods that still train on the retrieved data. Those are listed as neighbouring work and marked.
- **Results that go against the idea are listed the same way as results for it.** See the second table in [selection.md](selection.md).

## Terms

The field has not settled its vocabulary. These are the meanings used in this tracker, with a paper that uses each term.

| Term | Meaning here | Used in |
|---|---|---|
| Demonstration | A recorded episode of a task being done, by a robot or a person. | Throughout |
| In-context example | A demonstration at the moment it is placed in a model's context to guide what the model does next. The same recording can be training data in one paper and an in-context example in another. | Throughout |
| In-context learning | A model does a task it was not trained on because examples of it are in its context. Its weights do not change. | [In-Context Learning for Robots: Methods and Applications](https://arxiv.org/abs/2609.36012) |
| In-context imitation learning | In-context learning where the examples are demonstrations and the output is robot actions. | [In-Context Imitation Learning via Next-Token Prediction](https://arxiv.org/abs/2408.15980), [Instant Policy](https://arxiv.org/abs/2411.12633) |
| Behavior prompt | A demonstration used as the prompt, in the way a text prompt is used for a language model. | [What Enables In-Context Behavior Prompting for Manipulation?](https://arxiv.org/abs/2606.30457) |
| Demonstration retrieval | Choosing, from a store of demonstrations, the ones to use for the task at hand. In this tracker the term covers the choice itself. Papers use it both when the chosen demonstrations go into the context and when they go into training. | [ReWeight](https://arxiv.org/abs/2609.13851), [Similar Is Not Useful](https://arxiv.org/abs/2611.22295) |
| Experience retrieval | Fetching records of the robot's own earlier attempts, as distinct from demonstrations given to it. | [MemER](https://arxiv.org/abs/2510.20328) |
| Retrieval-augmented policy | A policy that is given retrieved demonstrations as extra input each time it acts. | [RICL](https://arxiv.org/abs/2508.02062), [RA-VLA](https://arxiv.org/abs/2608.25585) |
| Fixed weights | The model's parameters are not updated when the new demonstration is used. Papers also say frozen, training-free or without fine-tuning. | [Training-free Behavior Cloning](https://arxiv.org/abs/2609.30134) |
| Test-time adaptation | Any change in behaviour made while the robot is deployed. Some methods under this name keep the weights fixed and some update them, so check each paper. | [RA-VLA](https://arxiv.org/abs/2608.25585), [RoboTTT](https://arxiv.org/abs/2607.15275) |
| Closed-loop utility | How much a demonstration raises task success when the policy runs with it, measured by running the policy. Contrasted with similarity, which is measured without running anything. | [Similar Is Not Useful](https://arxiv.org/abs/2611.22295) |
| Vision-language-action model | A robot policy built on a vision and language model that outputs actions. Abbreviated VLA in most titles. | Throughout |
| World-action model | A model that predicts future observations together with actions. Abbreviated WAM. | [Fast-WAM](https://arxiv.org/abs/2603.16666) |

Companies use their own names for these ideas in product announcements. Those will be added once each has been read at its source.

## What is not here yet

- Figures that appear only in the body of a paper, including numbers of trials.
- Papers outside arXiv, and company announcements.
- Work on in-context reinforcement learning outside robotics.

## Adding or correcting an entry

Open an issue or a pull request with the arXiv link and the sentence from the paper that supports the change. Corrections from authors are welcome and are recorded in the change log.

## Who keeps this

This tracker is kept by the team behind [RoboDB](https://robodb.app), a search service for robot demonstration data. We have an interest in the question of how demonstrations are chosen, which is why results against retrieval are listed here in the same way as results for it, and why every figure is a quote with its source.
