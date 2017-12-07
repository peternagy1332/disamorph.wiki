# The error-prone Viterbi algorithm
As seen in the following table, despite the character-level sequence-to-sequence neural network, Disamorph-C1 could not predict the fifth, disambiguated analysis, assuming that the preceding four was disambiguated, only the log probability of the output sequence matters.

| Correct analyses                       | Disambiguated analyses                  | Log prob  | Network output
|----------------------------------------|-----------------------------------------|-----------|-------------------------
|ezer[/Num][Nom]                         | ezer[/Num][Nom]                         | -0.3984   | ezer[/Num][Nom]
|bocs[/N][Nom]                           | bocs[/N][Nom]                           | -8.715    | ....[/N][Nom]
|folytat[/V]ta[Pst.Def.3Sg]              | folytat[/V]ta[Pst.Def.3Sg]              | -1.121    | folytat[/V]t[Pst.NDef.3Sg]
|—                                       | —                                       | -8.345e-07| —
|,                                       | ,                                       | -1.192e-07| ,
|nagyon[/Adv]                            | nagyon[/Adv]                            | -0.0003115| nagyon[/Adv]
|kutya[/N]ul[Ess]                        | kutya[/N]ul[Ess]                        | -1.622    | kutya[/N][Nom]
|van[/V]ok[Prs.NDef.1Sg]                 | van[/V]ok[Prs.NDef.1Sg]                 | -1.073    | van[/V]t[Pst.NDef.3Sg]
|.                                       | .                                       | -1.192e-07| .

In addition, an interesting consequence can be deduced. Based on not 4 words, but their morphological analyses - meanings, sort of -, the analysis of the 5th word can be predicted.