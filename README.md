# Classification: Ranking Is Not Calibration

## Objective
I examined how classification models can rank default risks well while producing inaccurate predicted probabilities.

## Methodology
- Simulated 8,000 loans using a known default model.
- Fitted a logistic regression and a random forest and compared their AUCs.
- Retrained the random forest on a balanced sample and compared the predicted default rate with the true default rate.
- Applied Platt scaling using held-out observations to correct miscalibration.
- Evaluated decision costs by assigning a missed default 8 times the cost of a false alarm.
- Implemented expected calibration error (ECE) and created a module that reports discrimination and calibration separately.

## Key Findings
- Logistic regression and random forest achieved AUCs of 0.8389 and 0.8232, respectively, but the forest's predicted probabilities never exceeded 0.735.
- The balanced random forest achieved an AUC of 0.8249 but predicted an average default rate of 38.8%, compared with the true rate of 13.3%.
- Platt scaling reduced the Brier score from 0.1710 to 0.0930 and ECE from 0.2613 to 0.0242 without changing AUC.
- Calibration reduced decision costs from 791.7 to 508.3 per 1,000 decisions.

I found that a high AUC does not necessarily mean that predicted probabilities are accurate. When decisions depend on predicted probabilities, evaluating both discrimination and calibration is important.
