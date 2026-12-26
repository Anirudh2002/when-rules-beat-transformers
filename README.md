# When rules beat transformers

*And what happened when I scored them on the same sentences*

Anirudh Bharadwaj Ramesh · December 2026

For my MSc dissertation I fine-tuned BioBERT, PubMedBERT and SciBERT to classify sentences from biomedical abstracts. On the class I cared about most, all three scored an F1 of 0.00. A set of keyword rules scored 0.75.

I don’t read that as “rules are better than transformers”. On the other two classes the transformers were competitive, and often ahead. The rules won where there was almost nothing to learn from. The comparison also has three weaknesses, so I ran a fairer follow-up. There, a small language model trained on about 100 reviewed sentences roughly matched the rules.

## A three-class task with one very rare class

Each example is a sentence that mentions a virus and a host. The label says what the sentence claims about them: INFECTION, RESISTANCE, or UNKNOWN when no outcome is stated. RESISTANCE is the interesting class because negative findings are easily lost in a general “not positive” bucket.

Hand-labelling thousands of sentences wasn’t practical, so I used weak supervision. A rule-based classifier with keyword scores and negation handling labelled 2,481 candidate pairs. Those labels then trained the transformers. Only 35 of the 2,481, or 1.4%, were RESISTANCE.

For evaluation I used 178 separately reviewed examples, split into 124 for development and 54 for testing. An LLM drafted these labels and I verified them. I checked every RESISTANCE label and every disagreement with the rules by hand, and sample-checked the rest. This is not an independent expert gold standard.

## The rules’ whole lead comes from one class

The rules reached a macro-F1 of 0.697 on the test set. The best transformer, PubMedBERT, reached 0.473. Accuracy hides this completely: both score about 69%.

![F1 by class on the test set. RESISTANCE: rules 0.75, every transformer 0.00.](figures/f1-by-class.png)

*Source: the 9_3 and 9_4 result tables in the [project repository](https://github.com/Anirudh2002/virus-host-interaction-extraction/tree/main/results).*

Average only INFECTION and UNKNOWN and the order changes. PubMedBERT scores 0.71 and the rules 0.67. The development set points the other way, with the rules at 0.72 and the best transformer at 0.66, so I wouldn’t claim a winner on the common classes.

## The transformers had almost nothing to learn from

PubMedBERT, SciBERT and the reweighted BioBERT each trained on 1,306 examples. Only 26 of those were labelled RESISTANCE, which I worked out from the saved run sizes. The count for the plain BioBERT model scored here wasn’t saved. A later BioBERT run used cleaner labels and had just 17, taken from about 11 papers. When I audited those 17 by hand, only 6 were genuine statements of resistance. The rest were rule mistakes. That run never found the class either, on its weakly labelled validation set.

Published work suggests this is at or below the minimum, even if every label were right. [Tänzer and colleagues](https://arxiv.org/pdf/2105.00828v2) found that BERT needed about 25 examples of a class to predict it at all on a standard entity recognition benchmark, and about 100 to do it reasonably well. That is a different task, so treat it as a rough guide.

The usual fixes for imbalance didn’t help:

- **Oversampling:** repeating RESISTANCE examples five times left F1 at 0.00 on the weakly labelled validation set and lowered macro-F1.
- **Loss weighting:** multiplying the class weight by a further four left F1 at 0.00 on the reviewed test set.
- **Moving the threshold:** this looked unpromising too. The highest RESISTANCE probability the later BioBERT run gave any example was 0.115.

Reweighting makes the same few examples count for more. It can’t add ways of phrasing the idea that the model has never seen. A rule doesn’t have this problem, because I could write down what I already knew about how negative findings are worded.

Still, I tried only a few training settings, so I can’t blame the zeros on the data alone. The rematch below suggests the settings played a part.

## Error analysis: the rules over-predicted, then improved

An earlier version of the rules found the rare class by flagging far too much. Across the 178 reviewed examples it predicted RESISTANCE 58 times and was right 19 times.

| Reviewed label | Predicted INFECTION | Predicted RESISTANCE | Predicted UNKNOWN |
| --- | --- | --- | --- |
| INFECTION (98) | 49 | 21 | 28 |
| RESISTANCE (19) | 0 | 19 | 0 |
| UNKNOWN (61) | 11 | 18 | 32 |

Reading the development errors showed why. Single words such as “failed” and “restricted” were matching unrelated laboratory language, and common words for a positive result were missing. After I fixed those, precision on RESISTANCE rose from 0.33 on all 178 examples to 0.67 on development and 0.60 on test.

The final rules still got 17 of 54 test examples wrong. They found all 6 RESISTANCE examples but raised 4 false alarms. Their biggest weakness was INFECTION, where they missed 12 of 30.

The reviewed labels survive, so I could rerun the final rules on all 178 examples. The number of correct answers in each class matches the original saved results exactly. This is not a fresh test, because 124 of the 178 were used to tune the rules.

| Reviewed label | Predicted INFECTION | Predicted RESISTANCE | Predicted UNKNOWN |
| --- | --- | --- | --- |
| INFECTION (98) | 72 | 3 | 23 |
| RESISTANCE (19) | 3 | 16 | 0 |
| UNKNOWN (61) | 15 | 6 | 40 |

- **The changes helped overall.** They fixed 33 of the earlier version’s errors and broke 5 correct answers. Three of those 5 were genuine RESISTANCE examples, which is the price of higher precision.
- **Missing vocabulary is the largest error type.** In 23 of the 50 remaining errors, an INFECTION example was labelled UNKNOWN because no keyword counted.
- **A keyword is not a claim.** In 15 more, INFECTION keywords appeared but the sentence stated no outcome.
- **RESISTANCE F1 is 0.73 on all 178,** with a 95% interval of roughly 0.55 to 0.88 when I resample by paper.

One error can’t be fixed with better keywords. When a sentence names several viruses and hosts, the rules can’t tell which pair a keyword refers to, so one phrase can mislabel several pairs. In the reviewed set, the rules gave every pair in a sentence the same answer, yet 5 sentences contain pairs with different labels. Six of the 9 false RESISTANCE alarms came from sentences with more than one candidate pair.

**What I can’t show.** The files recording the development and test split were lost, along with the transformers’ individual predictions on the reviewed set. I can’t separate the rules’ test errors from their development errors, or say which reviewed examples each transformer got wrong. The transformer scores here come from saved summaries.

## Three reasons to read the comparison carefully

1. **The systems weren’t scored on the same rows.** The transformers needed both names to appear literally in the text, so they were scored on 35 of the 54 test examples. Working back from the saved recall figures, only 4 of those 35 were RESISTANCE. Across development and test, the transformers found 0 of 13, while the rules found 16 of 19 on the full sets.
2. **The rules had a head start.** I sampled the reviewed examples using an earlier version of the rules, and all 19 RESISTANCE examples were ones it had flagged. Examples the rules missed had little chance of appearing, so their recall is probably flattering. The transformers also learned from labels the rules wrote, mistakes included.
3. **The rare class is tiny.** The test score of 0.75 rests on 6 examples. Finding 6 of 6 is consistent with a true recall as low as 54% (95% exact interval). RESISTANCE was also far more common in the reviewed set (11%) than in the weak labels (1.4%), so expect more false alarms on real text.

What survives is narrower than the title: with a handful of noisy examples, those fine-tuned models never learned the class, while rules written from domain knowledge could detect it.

## A fairer rematch ends in a draw

To fix the first weakness, I scored every system on the same sentences. Of the reviewed sentences, 146 have one clear label. I split them into 102 for development and 44 for testing. I then fine-tuned a small language model, Qwen2.5-0.5B-Instruct, with LoRA, which trains only a small set of added weights.

| System, scored on the same 44 test sentences | Macro-F1 | 95% interval | RESISTANCE F1 |
| --- | --- | --- | --- |
| LoRA, trained on 102 reviewed sentences | 0.742 | 0.54 to 0.86 | 0.889 |
| Rules | 0.732 | 0.52 to 0.87 | 0.800 |
| LoRA, trained on all three sources | 0.652 | 0.45 to 0.79 | 0.727 |
| LoRA, 1,505 rule-made labels, matched settings | 0.539 | 0.35 to 0.74 | 0.333 |
| LoRA, 1,505 rule-made labels plus 160 mined | 0.499 | 0.31 to 0.70 | 0.333 |
| LoRA, 1,505 rule-made labels, lighter training | 0.497 | 0.30 to 0.70 | 0.333 |
| Always INFECTION | 0.254 | 0.22 to 0.29 | 0.000 |
| Same model, no fine-tuning | 0.200 | 0.10 to 0.28 | 0.200 |

**The best LoRA model and the rules can’t be separated.** Each got 32 of 44 right, and each found all 4 RESISTANCE sentences. The higher RESISTANCE F1 comes from one fewer false alarm.

**I can’t show that reviewed labels beat rule-made ones.** My first rule-label model had lighter training: one pass over the data and no repeated RESISTANCE examples. So I trained another with the same settings as the reviewed-label model, which were three passes with RESISTANCE examples repeated eight times. The reviewed labels still scored 0.21 higher in macro-F1, but the 95% interval for that gap runs from -0.02 to 0.42. The two models got 32 and 28 sentences right. That fits a real benefit, and it also fits none.

**Training settings matter too.** On the development set, the lighter run found none of the 10 RESISTANCE sentences, much like the dissertation models. The matched run found 3, for an F1 of 0.43. It had the same 7 rule-labelled RESISTANCE sentences to learn from. So a score of 0.00 can come partly from how a model is trained, not only from too little data.

I added the matched run after I had already seen the test scores. Each model was also trained only once, so I can’t say how much the scores vary between runs.

Three more limits apply:

- **The rules still have an advantage.** Most of the reviewed set was used to tune them, so some of these test sentences helped shape them.
- **Some papers appear on both sides.** Eight of the 44 test sentences come from papers that also have a development sentence. Without them the picture is the same: 0.74 for the best LoRA model and 0.72 for the rules.
- **The 160 mined sentences were labelled by an AI model, and I haven’t reviewed them.** They were used only for training.

## The class wasn’t quite what I thought

An AI-assisted reread of the RESISTANCE sentences raised a bigger question. I had defined the class as “this virus does not infect this host”. By that reading, 12 of the 14 sentences here are instead about a host population or its genes being resistant.

Those are different claims. A keyword rule that looks for “resistant” does well on the second kind, so part of the rules’ margin comes from how the class was labelled, not from better modelling. Splitting the class in two would be a better next step than more fine-tuning.

## What I would do differently

- **Count the rare class, and read it, before choosing a model.** Between 17 and 26 examples, many of them mislabelled, was the warning sign.
- **Check the labels and training settings before switching models.** Three encoders and two rebalancing methods all gave the same zero. In the rematch, changing only the training settings moved a model off zero on the development set.
- **Sample the test set independently of any system in the comparison,** and score every system on the same rows.
- **Report F1 for each class.** With accuracy alone, I would have called this a tie.
- **Version the evaluation labels.** Storing identifiers and labels without the text would have avoided losing them.

## License

© 2026 Anirudh Bharadwaj Ramesh. The text and chart are licensed under [CC BY 4.0](LICENSE). You can share and adapt them if you give credit.
