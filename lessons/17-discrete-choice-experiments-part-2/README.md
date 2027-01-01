# EvidenceLab #17 | Bonus or housing?

Discrete choice experiments, Part 2. You are offered a teaching post at a rural school for one year. Would you take a bonus worth 25% of your annual base pay, free housing near the school, or decline both? Now the bonus drops to 10%. Would you change your mind?

[Open in Colab](https://colab.research.google.com/github/amobionovo/EvidenceLab/blob/main/lessons/17-discrete-choice-experiments-part-2/EvidenceLab_17_Discrete_Choice_Experiments.ipynb) · [View the notebook](EvidenceLab_17_Discrete_Choice_Experiments.ipynb) · [Watch on YouTube](https://youtu.be/J7aeUhZblDI) · [Download the native 4K explainer](https://github.com/amobionovo/EvidenceLab/releases/download/lesson-17-discrete-choice-experiments-part-2/EvidenceLab_17_Masterclass_4K_v3.mp4) · [Sample questionnaire](https://docs.google.com/document/d/1H7BgVcTSWZMyvMSjSEBbMUMYNExxSqAk/edit) · [Captions](captions.srt)

[![EvidenceLab #17: Bonus or housing? Or walk away?](thumbnail.jpg)](https://youtu.be/J7aeUhZblDI)

In Colab, select **Runtime → Run all**. The notebook creates the data, fits the model and draws the charts. All 18 steps are explained in plain language, and no Python experience is needed.

If Colab reports **Too many sessions**, select **Manage sessions**, terminate a runtime you no longer need, and try **Runtime → Run all** again.

## Look at Option C

| Predicted choice, 600 simulated teachers | 25% bonus | 10% bonus |
| --- | ---: | ---: |
| Take the bonus | 26.4% | 15.5% |
| Take the housing | 41.5% | 47.7% |
| Decline both | 32.0% | 36.8% |
| **Willing to take the post** | **68.0%** | **63.2%** |

Housing became more popular when the bonus fell, yet fewer teachers were willing to take the post. Each simulated teacher answered one questionnaire with nine choice tasks. Eight tasks build a conditional logit model, and the ninth checks it: the model predicted 47.7% for housing, and 43.5% of the simulated teachers chose it. Both columns come from that same model, so they compare two hypothetical offers and do not track a change over time. Percentages are rounded and may not add to exactly 100.

## Five stages

![How to build a discrete choice experiment in five stages: attributes and levels; design and choice sets; pretest and survey; enter and check data; analyse and interpret. The model comes last.](infographic_animated.gif)

[View the still infographic](infographic.png)

1. Turn focus group themes into realistic incentives.
2. Combine incentives into offers people can compare.
3. Design and pretest the questionnaire.
4. Check the data. Choosing C is different from skipping a question.
5. Estimate preferences and explain how uncertain the results are.

A second simulated study follows 600 health workers deciding whether to return for another outbreak response rotation. In Step 17, change the bonus yourself and see what happens to all three choices.

A choice experiment records what people say they would choose. A field pilot shows who accepts, starts and stays.

## Free research toolkit

- **Explainer:** [Bonus or Housing? How Discrete Choice Experiments Shape Policy](https://youtu.be/J7aeUhZblDI) (10:40), or [download it in 4K](https://github.com/amobionovo/EvidenceLab/releases/download/lesson-17-discrete-choice-experiments-part-2/EvidenceLab_17_Masterclass_4K_v3.mp4)
- **Notebook:** [Google Colab](https://colab.research.google.com/github/amobionovo/EvidenceLab/blob/main/lessons/17-discrete-choice-experiments-part-2/EvidenceLab_17_Discrete_Choice_Experiments.ipynb)
- **Sample questionnaire:** [Google Doc](https://docs.google.com/document/d/1H7BgVcTSWZMyvMSjSEBbMUMYNExxSqAk/edit) or [Word file](sample_questionnaire.docx). Adapt and pretest it for your own research.
- **User guide:** [WHO, World Bank and CapacityPlus (2012)](https://www.capacityplus.org/files/resources/discrete-choice-experiment-user-guide.pdf). Start with Section 1.2.
- **Part 1:** [What would make you stay?](../16-discrete-choice-experiments/README.md)

## Method reading

- [Reed Johnson et al. (2013), constructing experimental designs, *Value in Health*](https://doi.org/10.1016/j.jval.2012.08.2223)
- [Hauber et al. (2016), statistical methods for the analysis of DCEs, *Value in Health*](https://doi.org/10.1016/j.jval.2016.04.004)
- [de Bekker-Grob et al. (2015), sample size requirements, *The Patient*](https://doi.org/10.1007/s40271-015-0118-z)
- [Lancsar and Swait (2014), external validity of DCEs, *PharmacoEconomics*](https://doi.org/10.1007/s40273-014-0181-7)
- [Ride et al. (2024), the DIRECT reporting checklist, *PharmacoEconomics*](https://doi.org/10.1007/s40273-024-01431-6)

All numerical findings in this lesson are simulated for teaching. No teachers or health workers were surveyed. The five stages are adapted from the WHO, World Bank and CapacityPlus user guide; those organizations did not conduct, review or endorse the simulated studies.

Dr. Amobi Andrew Onovo · See it. Understand it. Run it.
