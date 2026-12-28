# agentic-data-curation

**Can AI agents work out what data a model needs, and then collect, generate and curate it?**

This repository holds small experiments on how training data shapes a model, and on how much of the data work an agent can take over. It is a side project for my own learning, not research meant for publication. My main interest is computer vision.

## Why this exists

Language models, agents, image and video generators and 3D models learn from very different kinds of data, and many models now learn from several kinds at once. All of them depend on the same decisions: where to get good raw data, what to filter out, how much of each kind to use, and what to show the model at each stage of training.

I have never trained a large model, so I have always wondered how the people who do make these decisions. Generating a batch of data, training on it and trying again does not sound practical at that scale. Published work gives part of the answer: run many cheap experiments on small models, then use the results to choose the data for the large one. [DoReMi](https://arxiv.org/abs/2305.10429), for example, uses a 280M-parameter model to set the data mixture for an 8B-parameter model.

Small experiments are also what one person can afford, so that is where this project starts.

## Questions

### 1. What can a trained model tell us about its training data?

Suppose we have only the model. By talking to it, or by studying what it generates, can we recover what it was trained on and in what proportions?

A small diffusion model is a good test. If I train it on a dataset whose makeup I know, I can check how much of that makeup can be inferred from the generated images alone.

### 2. Can an agent run the data curation loop?

An agent could propose a dataset, train a small model on it, look at where the model fails, and change the data. I want to know whether this loop can discover:

- which features of the data matter for a task;
- how heavily each feature should be represented;
- how to mix data sources, and whether the mix should change during training.

### 3. Can an agent produce the data itself?

The agent could search the web for real data that is available to use, write programs that generate or render new data, or combine the two. It could also write the filtering rules and the pipeline. The result does not have to be purely synthetic. What matters is that the agent decides what goes into the dataset and builds it.

## Computer vision tasks

| Group | Tasks |
|---|---|
| 2D understanding | Recognition, segmentation |
| Dense prediction | Optical flow, correspondence |
| 3D | 3D models and related tasks |

For each task there are two things to learn: whether data built by an agent improves the model, and what the agent's choices reveal about the data the task needs.

## Related work

Parts of these questions have already been studied. This is a starting list, not a survey.

**Inferring training data from a model**

- [Data Mixture Inference](https://arxiv.org/abs/2407.16607) estimates the mix of languages and code in a tokenizer's training data from its merge rules.
- [Property Inference Attacks Against GANs](https://arxiv.org/abs/2111.07608) and [PriSampler](https://arxiv.org/abs/2306.05208) study how the proportion of an attribute in the training set can be inferred from GANs and diffusion models. PriSampler also proposes a defense.
- [Extracting Training Data from Diffusion Models](https://arxiv.org/abs/2301.13188) recovers individual training images that a model memorized.

**Choosing data with controlled experiments**

- [DataComp](https://arxiv.org/abs/2304.14108) and [DataComp-LM](https://arxiv.org/abs/2406.11794) provide standard training recipes and evaluations, so that different datasets can be compared fairly.
- [DoReMi](https://arxiv.org/abs/2305.10429) and [Data Mixing Laws](https://arxiv.org/abs/2403.16952) use small models to choose the data mixture for larger ones.
- [AutoFlow](https://arxiv.org/abs/2104.14544) learns how to render synthetic training data for optical flow by optimizing a model's performance on a target dataset.

**Agents that curate data**

- [Can Generalist Agents Automate Data Curation?](https://arxiv.org/abs/2606.04261) finds that coding agents can run the curation loop, but mostly adjust their current approach instead of trying new ones unless they are guided.
- [Exploring Autonomous Agentic Data Engineering for Model Specialization](https://arxiv.org/abs/2605.30407) lets agents plan, generate and refine training data for language models in specialized domains.
- [Agentic Data Curation](https://arxiv.org/abs/2612.06252) uses coding agents to improve the demonstrations that robot policies learn from. It shares this repository's name but is a separate project.
- [DatasetAgent](https://arxiv.org/abs/2507.08648) and [Labeling Copilot](https://arxiv.org/abs/2509.22631) use agents to build and label image datasets.

## Status

The project has just started, and there are no experiments yet.
