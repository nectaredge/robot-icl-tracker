# Robot in-context learning tracker: which demonstration should the robot be given?

A robot policy can now be shown a demonstration of a new task while it runs, with its weights left as they were, and sometimes it then does the task. When there are many demonstrations to choose from, somebody has to pick one. This tracker collects what has been published about that choice, including the results that say it does not matter.

Version 2, dated 22 December 2026.

## What the papers say so far

- **Choosing beats a random pick, in the few papers that tested it.** We know of 8 that put a chosen demonstration, or a chosen piece of past experience, against a random one while the robot works. In all 8 at least one way of choosing did better.
- **Looking similar is a weak guide.** In [the paper built to test this](https://arxiv.org/abs/2611.22295), the demonstrations that looked most similar did no better than random ones (55.7% and 55.5%), and the ones with the best measured success did better than both (66.4%). In [another](https://arxiv.org/abs/2610.40356) similarity did beat random, and a learned prediction of usefulness beat similarity, by the most where layouts varied.
- **A poor choice can be worse than none.** In [one test](https://arxiv.org/abs/2610.19495) a random clip took a policy from 47.0% to 36.0%.
- **Almost all of it is simulation.** Only one of the 8 made this comparison on a real robot, with 40 runs for each way of choosing.

The tables, with the number of runs and the limits of each paper, are in [choosing.md](choosing.md).

## What is here

| File | What it holds |
|---|---|
| [choosing.md](choosing.md) | The main page. 15 papers that change how the demonstration is chosen while the robot works, read in the full text, with runs, robot or simulation, and limits. |
| [against.md](against.md) | 12 results that are negative or null for demonstrations in context or for retrieval. |
| [measurements.md](measurements.md) | 111 published figures from papers about run-time use, each quoted word for word from the abstract. |
| [papers.md](papers.md) | All 157 papers, grouped by approach, with the date, whether the weights stay fixed, where it was evaluated, and one line on what it does. |
| [training-data.md](training-data.md) | 15 papers that choose data to train on. A neighbouring question, kept apart. |
| [data/](data) | The same records in a form a program can read. |
| [CHANGELOG.md](CHANGELOG.md) | What changed and when. |

This is not a complete list of robot in-context learning. For that, see [awesome-robots-icl](https://github.com/JethroJames/awesome-robots-icl), which covers the whole field and is much larger.

## How to read it

- **[choosing.md](choosing.md) comes from full papers, everything else from abstracts.** For the papers on that page we read the set-up and the comparison, not every page. For the rest, titles and dates come from the arXiv API, descriptions are written from the abstract, and figures are quoted from it.
- **Every figure was checked by program** against the text it came from. That catches a mistyped number. It does not catch a misunderstanding, so corrections are welcome.
- **An abstract is the authors' own summary.** It usually reports what worked. Treat [measurements.md](measurements.md) as a list of claims with their sources and not as a ranking.
- **Figures are not comparable across papers.** Tasks, robots, numbers of runs and baselines all differ.
- **"Weights fixed?" separates two kinds of paper.** Many use the words retrieval, memory or in-context for methods that still train on the retrieved data. Those are listed as neighbouring work and marked.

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

- Full-text reading of the papers that are not in [choosing.md](choosing.md).
- Papers outside arXiv, and company announcements.
- Work on in-context reinforcement learning outside robotics.

## Adding or correcting an entry

Open an issue or a pull request with the arXiv link and the sentence or table from the paper that supports the change. Corrections from authors are welcome and are recorded in the change log.

## Who keeps this

This tracker is kept by the team behind [RoboDB](https://robodb.app), a search service for robot demonstration data. We have an interest in the answer: if choosing the demonstration does not matter, neither does a service that finds one. That is why results against it are listed in the same way as results for it, and why every figure has its source.

## Licence

The tables, descriptions and data here are under [CC BY 4.0](LICENSE). You can reuse them, including commercially, if you credit "Robot in-context learning tracker, RoboDB" with a link to this repository and say if you changed anything. Paper titles and the passages quoted from abstracts belong to their authors.
