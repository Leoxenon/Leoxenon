# Xinyu Chen

**AI engineering · Multi-agent systems · Computer vision**  
Hong Kong Baptist University · BSc in Computer Science, AI concentration

I build software for teams of AI agents and study how vision models make mistakes. Two questions guide my work: when is extra coordination worth the cost, and what can an average score hide?

[Email me](mailto:xenon361522@gmail.com) · [Browse my repositories](https://github.com/Leoxenon?tab=repositories) · [Read my QoMEX paper](https://doi.org/10.1109/QOMEX69967.2026.11618325)

## Featured project

### [RelayDAG](https://github.com/Leoxenon/Collaboration-plugin-for-minecraft-ai-EMAS2027) · Who should plan the next step?

The agent that finds iron in Minecraft might not know how to smelt it. I built a JavaScript plugin that lets three language-model agents vote for a planner at each stage. A task graph tracks dependencies, and structured messages keep the agents up to date as work changes hands.

The dynamic team used **2.24× as many model calls** for one more success overall. The aggregate hid a larger gap on tasks where agents knew different procedures.

| Successful runs | Fixed planner | Dynamic planner |
| :--- | ---: | ---: |
| All 11 tasks | 72 / 110 | 73 / 110 |
| ↳ 3 of 11 with uneven knowledge | 1 / 30 | 9 / 30 |

Monitoring and recovery also varied, so the comparison doesn’t isolate the effect of voting.

**Explore the results offline.** From the plugin root, use Node.js 22 to summarize 330 comparison runs and 40 additional runs tracking planner changes. No Minecraft server or API key required.

```sh
node research/report.js
```

## Selected work

### [Chest X-ray classification](https://github.com/Leoxenon/Chest-X-Ray-Pneumonia-Classification) · Python, PyTorch

I tested how adding channel and spatial attention to ResNet18 affected pneumonia classification. When training from scratch, the model missed seven fewer positive cases but raised 19 more false alarms on the same 624 images. With pretrained weights, both error counts rose. The repository includes the comparisons and Grad-CAM visualizations.

### [Voice assistant for older adults](https://github.com/Leoxenon/smart_healthcare_app_for_hk_elderly) · TypeScript

During a visit to a Hong Kong care community, I saw residents enjoy conversations with our assistant once a social worker helped them start it. I built the interface and voice activation logic, then adjusted the speech clarity threshold and added wake phrase variants based on pronunciations I heard during the visit.

## Publication

[**Naturalistic Typographic Attacks on VLM-Based Image Quality Assessment**](https://doi.org/10.1109/QOMEX69967.2026.11618325)  
Ziyuan Luo, **Xinyu Chen**, Qi Song, Renjie Wan · IEEE QoMEX 2026

Can a word on a sign change how a model rates the entire photograph? I generated datasets and ran Q-Align experiments comparing text integrated into scenes with text overlaid on images.

## Get in touch

I’m open to AI engineering opportunities and research collaborations. If you’re testing how agents share knowledge or how vision models respond to text, I’d love to compare notes.

[**xenon361522@gmail.com**](mailto:xenon361522@gmail.com) · For bugs and reproducible examples, please open an issue in the relevant repository.
