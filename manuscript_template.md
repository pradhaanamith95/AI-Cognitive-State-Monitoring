% Manuscript source for IJIES (template-driven). Double-brace key = generated from results values.json; a TABLE marker = generated table. Edit this file, not manuscript_source.md.
TITLE: Operational AI Cognitive State Monitoring: Forecasting the First Verified Failure in Multi-Step Generation of a Small Language Model
AUTHORS: [Author name(s) to be supplied by the authors]
AFFIL1: [Affiliation, department, institution and country to be supplied]
AFFIL2:
EMAIL: Corresponding author's Email: [to be supplied]
ABSTRACT: Language model outputs are usually checked only after a failure is visible. This study asks whether intermediate signals forecast failure of a multi-step generation earlier than output-level monitoring. Cognitive state is treated strictly as an operational construct, namely a vector of observable output, uncertainty and hidden-state features. A small instruction-tuned model was monitored on a controlled ledger benchmark with exact step verification and on a public mathematics benchmark. On the ledger benchmark a hybrid monitor reached test AUROC {{auroc_E}} against {{auroc_A}} for output-only monitoring, but a linear probe was equal or better, and training inside single conditions, unseen perturbations and per-condition thresholds showed no reliable advantage. On the public benchmark, with a trace-level label, hidden-state monitors clearly outperformed output-only monitoring. Evidence comes from one small model.
KEYWORDS: Runtime monitoring, Language models, Early warning, Hidden-state probing, Uncertainty, Change-point detection, Reliability
---BODY---
# Introduction
Large language models are increasingly used for tasks that unfold over many dependent steps, such as multi-step arithmetic, tool use and long-context reasoning. In such tasks, errors can compound: a wrong intermediate value corrupts everything that follows. The usual safeguards are applied to the output, either by a verifier that checks a finished answer or by a confidence score read from the token distribution. Both react to a failure that has already been produced. A monitor that could warn a few steps earlier would allow a system to re-run, verify or abstain before the error propagates.

Hidden activations are a natural candidate for such a warning. Probes on hidden states can separate true from false statements [@azaria2023], detect hallucinations in real time without labels [@su2024mind; @chen2024inside], and predict the correctness of reasoning traces before they are complete [@zhang2025rm; @david2025; @yuan2026]. These studies show that internal information about correctness exists. They leave open a deployment question: if an alarm is raised at one step of a running generation, how often does it precede the first verified failure, at what false-alarm cost, and does it add anything over cheap output-level and task-prior information?

This paper treats that question as a measurement problem. We use the term *cognitive state* only as an operational label for the vector of signals that a monitor can observe (output features, token-level uncertainty and hidden-state statistics). We make no claim about consciousness, subjective experience or human-like cognition, and a change in this vector is never counted as a failure by itself. A failure is a verified event: the first step of a generation that violates an exact checker. A shift in internal signals is only a candidate precursor, and it is evaluated against that event.

The research questions are as follows. RQ1: can intermediate signals predict the next verified failure of a multi-step generation better than output-level signals? RQ2: does combining internal-state signals with output signals improve detection? RQ3: how well do monitors generalise across degradation mechanisms? RQ4: what are the false-alarm rate, lead time, calibration and overhead? RQ5: under which conditions does the approach fail?

The contributions are: (i) a formulation that evaluates monitors on the verified-correct prefix of a run, with labels defined by a future horizon and with alarms scored by false-alarm rate and lead time; (ii) a reproducible benchmark with exact step verification and five degradation conditions, including a controlled internal perturbation; (iii) a head-to-head comparison of prior-only, output-only, uncertainty, internal-scalar, probe, unsupervised healthy-baseline and hybrid monitors under one learner, one split and one calibration rule; (iv) five further experiments that test the main claim against validity threats (split seeds, threshold calibration, per-condition training, unseen perturbations, deployment-style evaluation) plus a public benchmark; and (v) an honest account of where the signals help and where they do not. The hybrid monitor combines established components and is not claimed to be a new algorithm. The experiments use one small open model and a synthetic task, so the findings are evidence about this setting, not a general statement about language models.

The paper is organised as follows. Section 2 reviews related work, Section 3 defines the problem, Section 4 describes the monitors, Section 5 the experimental setup, Section 6 the results, Section 7 the limitations and Section 8 concludes.

# Related work
## Hidden-state probes for truthfulness and correctness
Supervised classifiers on hidden activations separate true from false statements with accuracy of roughly 71 to 83 percent depending on the base model [@azaria2023]. Unsupervised and label-free internal-state detectors target hallucination in question answering [@su2024mind; @chen2024inside], and cheaper single-pass probes approximate sampling-based semantic entropy [@kossen2024; @farquhar2024]. Orgad et al. report that truthfulness information is concentrated in particular tokens and that detectors transfer poorly across datasets [@orgad2024], which motivates the cross-condition evaluation used here. These methods classify a statement or an answer; they do not forecast the first failure inside a running multi-step generation.

## Outcome prediction in reasoning traces
Closer to our setting, a probe on intermediate hidden states of reasoning models verifies intermediate answers and carries information about the correctness of future answers, which has been used to stop reasoning early [@zhang2025rm]. Eventual correctness has been reported to be linearly decodable after only a few reasoning tokens, together with a warning that accuracy drops on harder items can be selection artefacts [@david2025]. A probe reaches high trace-level AUROC across several model families while steering and patching interventions fail to repair errors, which the authors summarise as a diagnostic but not causal signal [@yuan2026]. Step-level truthfulness has also been read from attention heads to guide beam search [@chen2025dhc]. These works are preprints at the time of writing, apart from the last, which states acceptance at AAAI-26. They establish that internal correctness signals exist. They do not, to the extent we could determine from their abstracts, report false alarms per run, lead time before a verified first failure, or an explicit prior-only control; this is a gap in our reading and not a claim that such work does not exist.

## Output uncertainty and calibration
Maximum softmax probability is a standard baseline for detecting errors [@hendrycks2017], and modern networks are often miscalibrated [@guo2017]. Language models can estimate whether their own answers are valid and whether they know an answer [@kadavath2022]. Uncertainty from partial generations is being studied as an early-estimation problem [@zhu2026]. Output confidence is the black-box counterpart of the internal monitors here and is represented by our uncertainty monitor.

## Runtime monitors, shift detection and change-point methods
For classifiers, runtime monitors compare activation patterns with those seen in training [@cheng2019; @henzinger2020], Mahalanobis scores on features detect out-of-distribution inputs [@lee2018], and two-sample tests detect dataset shift [@rabanser2019]. Shift is not the same as failure: a distribution change can leave accuracy unchanged. Sequential methods such as CUSUM [@page1954] and Bayesian online change-point detection [@adams2007] detect changes in a stream. We implement a Mahalanobis detector and CUSUM as the unsupervised healthy-baseline comparators and do not implement Bayesian change-point detection.

## Behavioural degradation and early warning
Behavioural studies document degradation with context length and position [@liu2024lost; @hsieh2024], unfaithful chains of thought [@turpin2023], repetitive degeneration [@holtzman2020] and training-time collapse [@shumailov2024]. In ecology and climate science, generic statistical indicators precede some critical transitions [@scheffer2009]. We use the latter only as an analogy for warning before visible failure; we do not claim that language models have tipping points.

## Difference from the closest work
The closest studies probe hidden states to predict correctness [@zhang2025rm; @david2025; @yuan2026]. The present study differs in the evaluation formulation: monitors are scored on the pre-failure prefix of each run with a future-horizon label, thresholds are calibrated to a run-level false-alarm budget on a validation split, a prior-only control is included, and generalisation is tested by withholding whole degradation mechanisms. It does not propose a more accurate probe.

# Problem formulation
Let M be a causal language model, x the prompt (instructions, few-shot examples and the problem), and let greedy decoding produce K step lines, each ending with a newline token. Step s is correct if it passes an exact checker (Section 5.2). Let $\tau$ be the index of the first incorrect step, with $\tau$ undefined if all K steps are correct. The monitor index t is the number of completed steps seen so far, with t = 0 meaning that only the prompt has been processed. The monitor is run at t = 0, 1, ..., $\tau$ - 1 for failing runs and t = 0, ..., K - 1 for runs without failure, so it only sees the verified-correct prefix. For a horizon H the label at t is

$$ y_t=\mathbf{1}\left[1\le\tau-t\le H\right] $$ {#eq:label}

so that $y_t$ = 1 means that the first failure occurs within the next H steps. The default is H = 2. Features at t use only information produced before step t + 1 is generated; the failing step itself is never used. The monitor outputs a risk score $\rho_t$, and an alarm is raised when the score reaches a threshold $\theta$ (Section 4.5).

Three quantities must be kept apart ({@fig:timeline}): an *internal signal change*, which is a movement of monitored features; an *output-level warning*, which is a warning derived from the generated text alone; and an *actual future degradation*, which is the verified event $\tau$. An internal shift may reflect a valid but different computation, so it is evaluated only through its relation to $\tau$. A warning counts as early only if it is raised at an index t <= $\tau$ - 1, which is at least one monitoring step before the failing step.

!fig[single] figures/fig_timeline.png | Schematic of the three quantities that must be distinguished. The curves are illustrative, not measured data. {#fig:timeline}

Healthy and degraded computation are defined operationally. A healthy run is one in which all K steps are verified correct. Degradation is an externally verified failure, either arising naturally under a harder condition or following a controlled perturbation (Section 5.1). No anomaly score is ever called degradation without such an event.

# Monitors
!fig[full] figures/fig_architecture.png | Architecture of the monitor. Solid arrows are data flow at run time; the dashed path indicates that verified labels are used only for training and calibration. {#fig:arch}

{@fig:arch} shows the architecture.

## Observable features
At each t the monitor receives five feature blocks. The prior block P contains t, K, t/K, the number of digits per operand and the number of distractor lines; it describes the task, not the model. The output block O contains the number of tokens of the last step, the number of result digits, the log magnitude of the result, a flag for an operand-free repetition of the previous step, and the fraction of non-digit characters. The uncertainty block U contains the mean and maximum token entropy of the last step, the minimum top-1 probability and top-2 margin, the mean log probability of the emitted tokens, and the maximum entropy and minimum top-1 probability over the result digits. The internal block I contains the hidden-state norm at layers 0, 6, 12, 18 and 24 (mean over the step tokens) and the cosine drift of the step-end hidden vector at layers 12 and 24,

$$ d_t^{(\ell)}=1-\frac{v_t^{(\ell)}\cdot v_{t-1}^{(\ell)}}{\left\|v_t^{(\ell)}\right\|\left\|v_{t-1}^{(\ell)}\right\|} $$ {#eq:drift}

computed against the previous step and against the running mean of earlier steps (four drift values). Here $v_t^{(\ell)}$ is the hidden vector of layer l at the newline token that ends step t, and at t = 0 the last prompt token is used. The vectors $v_t=[v_t^{(12)};v_t^{(24)}]$ have 1792 dimensions. The scalar unc and int features form a 16-dimensional vector $u_{t}$.

## Healthy baseline and normalisation
A healthy reference set R is formed from the pre-failure rows of non-failing training runs of the reference condition only (Section 5.3). From R we compute the mean and standard deviation of $u_{t}$ and, for each of the two layers, a PCA basis with 16 components fitted to $v_t^{(\ell)}$. Scalar features are standardised and clipped,

$$ z_t=\mathrm{clip}\left(\frac{u_t-\mu}{\sigma},-10,10\right) $$ {#eq:z}

with a small constant added to $\sigma$ for numerical stability. Let $c_{\ell,j}(t)$ be the j-th PCA coordinate of $v_t^{(\ell)}$, $s_{\ell,j}$ its standard deviation over R, $W_\ell$ the basis and $r_\ell$ the mean reconstruction residual over R. The Mahalanobis-type and residual scores are

$$ m_{\ell}(t)=\sqrt{\frac{1}{16}\sum_{j=1}^{16}{\left(\frac{c_{\ell,j}(t)}{s_{\ell,j}}\right)^{2}}} $$ {#eq:maha}

$$ e_{\ell}(t)=\frac{\left\|v_t^{(\ell)}-W_{\ell}c_{\ell}(t)\right\|}{r_{\ell}} $$ {#eq:resid}

and a scalar anomaly score is $a_{t}$ = min(20, rms of $z_{t}$),

$$ a_t=\min\left(20,\sqrt{\frac{1}{16}\sum_{j=1}^{16}{z_{t,j}^{2}}}\right) $$ {#eq:anom}

The baseline block $A_{t}$ collects [$m_{12}$, $e_{12}$, $m_{24}$, $e_{24}$, $a_{t}$] and the baseline-residual features are $g_{t}$ = [$z_{t}$; $A_{t}$].

## Temporal features
For each run the monitor keeps an exponentially weighted average and a short-window slope of $g_{t}$,

$$ \bar{g}_t=\lambda g_t+(1-\lambda)\bar{g}_{t-1} $$ {#eq:ewma}

with $\lambda$ = 0.5 and the first value used to initialise, and the least-squares slope $b_{t}$ over the last w = 3 points (zero when fewer than two points exist). The temporal block is $T_{t}$ = [ewma; $b_{t}$]. The CUSUM comparator uses

$$ S_t=\max\left(0,S_{t-1}+a_t-\kappa\right) $$ {#eq:cusum}

with $\kappa$ = 0.5, reset for every run.

## Risk model
The hybrid monitor E concatenates the blocks P, O, U, I, Z, A and T (about 80 features), standardises them with training statistics and fits an L2-regularised logistic regression with balanced class weights,

$$ \rho_t=\frac{1}{1+\exp\left(-\left(\beta^{\top}x_t+\beta_0\right)\right)} $$ {#eq:risk}

where $x_{t}$ is the standardised feature vector. The regularisation strength C is chosen from {0.01, 0.1, 1} by validation AUROC. A gradient-boosting variant is reported in the ablation. All supervised monitors use the same learner, class weighting, grid and splits, and differ only in the feature blocks.

## Threshold calibration and alarms
Let N be the set of non-failing validation runs and $a_{r}$($\theta$, k) the first index at which the score of run r has been at least $\theta$ for k consecutive evaluation points. The alarm threshold is the most sensitive value whose validation false-alarm rate does not exceed $\alpha$,

$$ \theta=\min\left\{\theta':\mathrm{FAR}_{\mathrm{val}}(\theta')\le\alpha\right\} $$ {#eq:thr}

where FAR($\theta$) is the fraction of runs in N with a defined alarm time. The default is $\alpha$ = 0.10 and k = 1. At test time the first alarm at t <= $\tau$ - 1 yields a lead time $\tau$ - t in steps. Run-level recall is the fraction of failing runs with such an alarm. Alarm persistence k > 1 is evaluated in the ablation. Possible actions on an alarm (verification, abstention, re-generation) are not evaluated here, and the monitor logs its scores per step so that an alarm can be diagnosed afterwards.

## Monitors compared
Eight monitors are compared ({@tab:monitors}). Monitors P to C2 and E are trained with the common learner; D1 and D2 are unsupervised and use only the healthy baseline. The linear probe C2 projects $v_{t}$ onto 32 principal components and adds the prior block.

<<TABLE:monitors|monitors|single|Monitors and the feature blocks they use. The codes P to E label the rows of the later tables.>>

## Pseudocode and complexity
Algorithm 1 (fit). (1) Collect runs, verify each step, find $\tau$. (2) Split runs into train, validation and test. (3) Build R and fit $\mu$, $\sigma$ and the PCA bases on R. (4) Build $x_{t}$ for all training rows and fit the logistic model for each C. (5) Pick C by validation AUROC. (6) Compute validation scores and set $\theta$ by the calibration rule. Algorithm 2 (monitor a running generation). For t = 0, 1, ...: read the step-end hidden vectors, token statistics and text of the last step; compute $u_{t}$, $z_{t}$, $A_{t}$ and the temporal features; compute $\rho_t$; if $\rho_t$ >= $\theta$ for k consecutive steps, raise an alarm and log the block contributions. The per-step cost is two 1792-by-32 projections and a dot product of about 80 features, that is O(d) in the hidden size d, and the memory is a window of three feature vectors.

# Experimental setup
## Model, hardware and software
The monitored model is Qwen2.5-0.5B-Instruct [@qwen2024] (24 layers, hidden size 896), decoded greedily in float16 on an Apple M1 laptop with 8 GB of memory (PyTorch 2.2.2, Transformers 4.57.6, scikit-learn 1.6.1, Python 3.9). Hidden states and logits are read directly in an instrumented decode loop. The model is white-box; the output and uncertainty monitors use only text and token probabilities and therefore have a black-box equivalent, while the internal monitors need activation access.

## Ledger benchmark and conditions
A problem gives a start value and K signed integer operations, and the model must write one line per operation in the form "k. previous op number = result". The checker accepts a step only if it is well formed, the step number, operand and sign are echoed correctly, and the result equals the true running value. A format violation or a missing line is a constraint violation and counts as failure. Running values are kept non-negative. Two fixed few-shot examples with K = 4 precede every problem. Problems are generated from seeded random streams. The benchmark is synthetic arithmetic bookkeeping and does not reproduce all real failure modes.

Five conditions are used, each with 200 runs, 1000 runs in total ({@tab:conds}). The reference condition has eight steps of two-digit operands. Longer chains and three-digit operands raise the failure rate through error accumulation and per-step difficulty. The context condition prepends 25 irrelevant ledger-like lines. In the noise condition, Gaussian noise proportional to the root-mean-square activation is added to the layer-12 output of every generated token from an onset step (two, three or four) onward, with the scale ramping up over two steps to 0.6; the noise level was chosen from pilot runs of eight to sixteen problems and turned out stronger than intended. Context-condition size was reduced from 40 to 25 lines before any run of that condition was completed, because the longer prompt exceeded the memory of the machine.

<<TABLE:conds|conds|full|Conditions, 200 runs each, and the share of runs with at least one verified failure.>>

## Split, leakage control and protocol
!fig[single] figures/fig_pipeline.png | Evaluation pipeline: data collection, verification, run-level split, fitting, calibration and testing. {#fig:pipe}

The pipeline is shown in {@fig:pipe}. Runs are split by a hash of the run index into 50 percent training, 20 percent validation and 30 percent test (100, 39 and 61 runs per condition, giving {{n_rows_test}} monitored test steps from {{n_rows_all}} in total). The healthy baseline is built from non-failing training runs of the reference condition only. Models are fitted on the training split, C and the thresholds are chosen on the validation split and the test split is used for reporting. Bootstrap resampling is done over whole runs because steps of a run are dependent. The monitor list, features, horizon, false-alarm target and splits were fixed before test scores were computed. During the study, pilot runs informed the noise level, and an implementation error in the CUSUM score (a mis-shaped array) was found and fixed before the final run; the final numbers come from the corrected code (Section 7).

## Metrics and statistics
Step-level metrics on the test split are AUROC, defined as

$$ \mathrm{AUROC}=\Pr\left(s^{+}>s^{-}\right)+\frac{1}{2}\Pr\left(s^{+}=s^{-}\right) $$ {#eq:auroc}

where s+ and s- are the scores of a randomly drawn positive and negative test row, and average precision (AUPRC), whose chance level is the prevalence of positive rows ({{prevalence}}). Calibration is measured by the Brier score and by the expected calibration error with ten bins,

$$ \mathrm{ECE}=\sum_{b=1}^{10}{\frac{n_b}{n}\left|\bar{p}_b-\bar{y}_b\right|} $$ {#eq:ece}

Run-level metrics use the validation-calibrated threshold: recall (failing runs with an alarm at least one step before $\tau$), the false-alarm rate (non-failing runs with any alarm), false alarms per 100 monitored steps of non-failing runs, and the median lead time in steps. Intervals are 95 percent percentile bootstrap intervals over runs with 1000 resamples; differences between monitors are computed on the same resamples. No significance tests or multiplicity corrections are used and intervals are the basis for statements; the test split has {{n_fail_test}} failing and {{n_ok_test}} non-failing runs.

## Additional experiments on validity threats
Six further experiments follow the main protocol. (i) *Split seeds*: the 50/20/30 split is repeated with five different hash salts. (ii) *Threshold calibration*: besides the pooled empirical rule, a split-conformal rule sets the threshold at the finite-sample-corrected quantile of order (1 - $\alpha$) of the per-run maximum score over healthy validation runs, either pooled or separately for each condition (which assumes that the condition is known). (iii) *Per-condition training*: monitors are trained, selected and tested inside one condition, with the shared healthy baseline. (iv) *Unseen perturbations*: monitors trained on the original five conditions are evaluated, without refitting or recalibration, on 200 runs each of three new perturbations: noise of scale 0.4 at layer 12, scale 0.4 at an early layer (index 4) and scale 0.8 at a late layer (index 20); the last scale was interpolated from pilot runs (0.4 gave 6 percent and 1.2 gave 88 percent failing runs). (v) *Deployment-style evaluation*: the monitor also runs on the steps after the first failure, the label becomes "already failed or imminent", and all monitors are retrained on that label. (vi) *GSM8K*: the test split of a public benchmark of grade-school word problems [@cobbe2021] (MIT licence; first {{x_gsm_n}} problems) is solved by the same model with two fixed terse few-shot examples from the training split. Steps are the generated lines before the final "Answer" line, the label is whether the final answer is wrong (a trace-level label, since no step-level ground truth exists), the prior block holds the step index and question statistics, and the healthy reference is formed from correct training traces. A second, larger model could not be run on the available hardware (Section 7).

# Results
All numbers in this section are produced by the evaluation scripts from the files in the results folder. Interpretation is marked as such.

## Comparison of monitors
{@tab:main} and {@fig:auroc} give the main comparison at H = 2. The task-prior monitor reaches AUROC {{auroc_P}} [{{auroc_lo_P}}, {{auroc_hi_P}}] and the output-only monitor {{auroc_A}} [{{auroc_lo_A}}, {{auroc_hi_A}}]; adding output features to the prior changes nothing measurable. The uncertainty monitor reaches {{auroc_B}}, which is close to the prior, consistent with the model being almost deterministic (mean token entropy {{ent_ref}} nats per step in the reference condition). Internal scalars reach {{auroc_C}} [{{auroc_lo_C}}, {{auroc_hi_C}}] and the linear probe {{auroc_C2}} [{{auroc_lo_C2}}, {{auroc_hi_C2}}]. The hybrid monitor reaches {{auroc_E}} [{{auroc_lo_E}}, {{auroc_hi_E}}], which is higher than the output-only monitor by {{dE_A}} [{{dE_A_lo}}, {{dE_A_hi}}] and higher than the prior-only monitor by {{dE_P}} [{{dE_P_lo}}, {{dE_P_hi}}]. It is not higher than the probe: the difference is {{d_vsC2}} [{{d_vsC2_lo}}, {{d_vsC2_hi}}] in the hybrid minus probe direction. The unsupervised detectors are weak: the Mahalanobis detector reaches {{auroc_D1}} and CUSUM {{auroc_D2}}, the latter indistinguishable from chance.

<<TABLE:main|main|full|Test results at H = 2. Recall, false-alarm rate (FAR) and median lead (steps) are at the threshold calibrated on validation data for a 10 percent false-alarm target. A dash means that no threshold met the target.>>

!fig[single] figures/fig_auroc.png | Test AUROC with 95 percent bootstrap intervals. {#fig:auroc}

## Alarms, false alarms and lead time
At thresholds calibrated for a 10 percent false-alarm rate, the hybrid monitor warns for {{rl_recall_E}} [{{rl_recall_lo_E}}, {{rl_recall_hi_E}}] of failing runs, with a realised false-alarm rate on healthy test runs of {{rl_far_E}} [{{rl_far_lo_E}}, {{rl_far_hi_E}}] and a median lead time of {{lead_E}} steps. The output-only monitor warns for {{rl_recall_A}} [{{rl_recall_lo_A}}, {{rl_recall_hi_A}}] at a realised rate of {{rl_far_A}}; the recall difference E minus A is [{{recall_EA_lo}}, {{recall_EA_hi}}]. The realised false-alarm rates exceed the 10 percent target for several monitors because the threshold is fitted on a validation set with {{healthy_val}} healthy runs and does not transfer exactly to the test split. The prior-only monitor never meets the target, since its score takes a few distinct values and any alarm flags whole groups of steps. {@fig:opcurve} shows the trade-off over targets of 5, 10, 20 and 30 percent: the hybrid monitor, the probe and the internal scalars lie clearly above the output, uncertainty and unsupervised monitors at similar false-alarm rates.

!fig[single] figures/fig_opcurve.png | Recall against the realised false-alarm rate at validation targets of 5, 10, 20 and 30 percent. {#fig:opcurve}

## Per-condition performance and where the gain comes from
Pooled AUROC mixes conditions of different difficulty. {@tab:percond} reports AUROC inside each condition. The hybrid monitor is not better than the output-only monitor in the reference condition ({{Ecell_auc_clean_K8_2d}} against {{Acell_auc_clean_K8_2d}}) and is worse in the long-chain condition ({{Ecell_auc_clean_K14_2d}} against {{Acell_auc_clean_K14_2d}}). It is better in the three-digit ({{Ecell_auc_clean_K8_3d}} against {{Acell_auc_clean_K8_3d}}) and context conditions ({{Ecell_auc_ctx_K8_2d}} against {{Acell_auc_ctx_K8_2d}}) and equal in the noise condition ({{Ecell_auc_noise_K8_2d}}). The macro-average over conditions is {{macro_E}} [{{macro_lo_E}}, {{macro_hi_E}}] for the hybrid and {{macro_A}} [{{macro_lo_A}}, {{macro_hi_A}}] for output-only, and the difference has interval [{{macro_EA_lo}}, {{macro_EA_hi}}], so a within-condition advantage is not established. The probe has the highest macro-average ({{macro_C2}}).

<<TABLE:percond|percond|single|AUROC inside each condition (test split, H = 2); rows are monitor codes from Table 1.>>

Alarm behaviour is also uneven. In the hybrid monitor, {{E_det_noise}} of the {{E_det_total}} warned failing runs come from the noise condition, where {{Ecell_rec_noise_K8_2d}} of {{E_nf_noise}} failing runs are warned; in the other conditions together, {{E_det_other}} of {{E_nf_other}} failing runs are warned (recall {{E_recall_other}}). The false-alarm rate on healthy runs is {{Ecell_far_clean_K14_2d}} for the long-chain condition and {{Ecell_far_noise_K8_2d}} for the noise condition (only {{Ecell_nok_noise_K8_2d}} healthy runs), but {{Ecell_far_ctx_K8_2d}} for the context condition. A single pooled threshold therefore over-alarms where failures are common and almost never alarms in the reference and context conditions. This is the main failure mode that we observed.

## Ablation
The ablation ({@tab:ablation}) removes feature blocks from the hybrid monitor. Removing a single block (output, uncertainty, internal scalars, z-scores, anomaly scores, temporal features or prior) changes AUROC by at most about 0.002, and removing the internal scalars changes it by {{d_noI}} [{{d_noI_lo}}, {{d_noI_hi}}]. Removing the baseline-residual group (Z, A and T together) gives a difference of {{d_noZAT}} [{{d_noZAT_lo}}, {{d_noZAT_hi}}]. Removing all internal information (I, Z, A and T) lowers AUROC by {{d_noInternal}} [{{d_noInternal_lo}}, {{d_noInternal_hi}}], an interval that excludes zero. This last variant was added after the first ablation because single-block removal is not informative when blocks are redundant; it was not in the original list. Interpretation: internal information helps the pooled score, but it is spread over redundant blocks. A gradient-boosting learner reaches AUROC {{ab_gbm_auroc}} with recall {{ab_gbm_recall}} and false-alarm rate {{ab_gbm_far}}. Requiring two or three consecutive scores above threshold lowers recall to {{ab_k2_recall}} and {{ab_k3_recall}} with false-alarm rates of {{ab_k2_far}} and {{ab_k3_far}}.

<<TABLE:ablation|ablation|single|Ablation of the hybrid monitor (test, H = 2). The variant -X removes block X; lambda and w are the temporal parameters. Alarm columns use the threshold calibrated on validation data.>>

## Generalisation across mechanisms and horizons
In the leave-one-condition-out test ({@tab:loco}) a whole condition is removed from training, validation and the healthy baseline, and the monitor is evaluated on that condition's test split. For the hybrid, AUROC is {{loco_E_ctx_K8_2d}} for the context condition (against {{Ecell_auc_ctx_K8_2d}} in the main protocol) and {{loco_E_noise_K8_2d}} for noise (against {{Ecell_auc_noise_K8_2d}}), whereas the long-chain and three-digit conditions show no drop ({{loco_E_clean_K14_2d}} and {{loco_E_clean_K8_3d}}). The probe is stable ({{loco_C2_ctx_K8_2d}} for context and {{loco_C2_noise_K8_2d}} for noise). In the noise condition the prior-only monitor already reaches {{loco_P_noise_K8_2d}}, because failures cluster at early steps of that condition, so the high noise AUROC of all monitors says little about internal signals. Across horizons of one, two and three steps, the hybrid AUROC is {{hz_E_1}}, {{hz_E_2}} and {{hz_E_3}} and that of the output monitor is {{hz_A_1}}, {{hz_A_2}} and {{hz_A_3}}; forecasting gets harder with distance, as expected.

<<TABLE:loco|loco|single|Leave-one-condition-out AUROC (H = 2); column = withheld condition.>>

## Calibration and overhead
The raw risk of the class-balanced hybrid is poorly calibrated (ECE {{ece_raw}}, Brier {{brier_raw}}), as expected from balanced weights. A Platt rescaling fitted on the validation split reduces ECE to {{ece_platt}} and Brier to {{brier_platt}} on the test split, without changing the ranking. Scoring takes about {{score_us}} microseconds per step on the laptop CPU (average over batch scoring of all test steps). Instrumented decoding (hidden states for all layers and full token statistics) took {{ovh_instr}} s for a batch of eight runs against {{ovh_plain}} s for plain generation of a similar number of tokens, a ratio of {{ovh_ratio}} (three repetitions on a laptop that was also running other work; the comparison is not token-matched). Almost all overhead therefore comes from extracting activations, not from scoring.

## Additional experiments on validity threats
*Split variability.* Over five split salts the hybrid minus output-only AUROC is {{x_seed_dEA}} with standard deviation {{x_seed_dEA_sd}} (range {{x_seed_dEA_min}} to {{x_seed_dEA_max}}), always positive. The macro-average difference is {{x_seed_mEA}} with standard deviation {{x_seed_mEA_sd}} (range {{x_seed_mEA_min}} to {{x_seed_mEA_max}}), positive in every split but small. The hybrid and the probe are equal ({{x_seed_dEC2}} with standard deviation {{x_seed_dEC2_sd}}). The realised false-alarm rate of the hybrid averaged over splits is {{x_seed_far_E}} with standard deviation {{x_seed_far_sd_E}}, so the value of {{rl_far_E}} on the main split was on the high side.

*Threshold calibration.* ({@tab:calib}) A pooled conformal rule reproduces the pooled empirical rule for the hybrid (recall {{x_cal_E_pooled_rec}}, false-alarm rate {{x_cal_E_pooled_far}}), and the false-alarm rate in the worst condition stays at {{x_cal_E_pooled_worst}}. Per-condition conformal thresholds control the overall false-alarm rate ({{x_cal_E_percond_far}}; worst condition {{x_cal_E_percond_worst}}), but recall collapses to {{x_cal_E_percond_rec}} (probe {{x_cal_C2_percond_rec}}, output-only {{x_cal_A_percond_rec}}). Interpretation: the recall of 0.38 under a pooled threshold comes largely from separating conditions, not from ranking runs inside a condition.

<<TABLE:x_calib|calib|single|Threshold rules at a 10 percent target (test split, H = 2).>>

*Per-condition training.* ({@tab:within}) When monitors are trained and tested inside one condition, the hybrid is not distinguishable from output-only monitoring in {{x_within_ci_all_include0}} five conditions (all intervals of the difference include zero). In the reference condition the hybrid AUROC is {{x_within_E_K8}}, which is chance level.

<<TABLE:x_within|within|full|AUROC when training and testing inside one condition (test split, H = 2).>>

*Unseen perturbations.* ({@tab:unseen}) On three perturbations never used for training, the hybrid reaches AUROC {{x_un_s04_E}}, {{x_un_early_E}} and {{x_un_late_E}}, against {{x_un_s04_P}}, {{x_un_early_P}} and {{x_un_late_P}} for the prior-only monitor, so there is no clear advantage. At the original threshold, the hybrid warns on {{x_un_s04_Efar}} and {{x_un_late_Efar}} of the healthy runs of the layer-12 and late-layer perturbations (recall {{x_un_s04_Erec}} and {{x_un_late_Erec}}), but on only {{x_un_early_Efar}} of those of the early-layer perturbation (recall {{x_un_early_Erec}}). The monitor therefore reacts to the perturbation and not to the failure: an internal shift is not a failure, as the problem formulation warned.

<<TABLE:x_unseen|unseen|full|Monitors trained on the original conditions, evaluated on unseen perturbations (AUROC, H = 2; recall and FAR of the hybrid at the original threshold).>>

*Deployment-style evaluation.* ({@tab:deploy}) When the monitor runs on whole runs and the label includes steps after the first failure, the hybrid has the highest AUROC ({{x_dep_auc_E}}; output-only {{x_dep_auc_A}}, uncertainty {{x_dep_auc_B}}). Most of this comes from detecting a failure after it has occurred: the AUROC for post-failure rows against negatives is {{x_dep_post_E}} for the hybrid and {{x_dep_post_B}} for the uncertainty monitor, whereas the forecast AUROC on pre-failure rows is {{x_dep_pre_E}} against {{x_dep_pre_A}} for output-only. The uncertainty monitor alerts at or right after the failing step for {{x_dep_late_B}} of failing runs, which shows that token confidence is informative concurrently but not predictive.

<<TABLE:x_deploy|deploy|single|Deployment-style evaluation on whole runs. All and Pre: AUROC on all rows and on pre-failure rows; Early: alarm before the first failure; Late: first alarm at or after it; FAR on healthy runs.>>

*Public benchmark.* ({@tab:gsm}) The model solved {{x_gsm_acc}} of the {{x_gsm_n}} GSM8K problems; {{x_gsm_ntest}} runs form the test split. The hybrid monitor reaches AUROC {{x_gsm_auc_E}} [{{x_gsm_lo_E}}, {{x_gsm_hi_E}}] for predicting a wrong final answer, against {{x_gsm_auc_A}} for output-only monitoring and {{x_gsm_auc_P}} for the prior-only monitor; the probe reaches {{x_gsm_auc_C2}} and the unsupervised Mahalanobis detector {{x_gsm_auc_D1}}. The hybrid minus output-only difference is {{x_gsm_d_E}} [{{x_gsm_dlo_E}}, {{x_gsm_dhi_E}}].

<<TABLE:x_gsm|gsm|full|GSM8K trace-level forecasting of a wrong final answer (test split).>>

## Discussion
The measured picture is mixed and, after the additional experiments, more negative than the main comparison alone suggests. Internal signals carry usable information at the pooled level: monitors that see them warn for a substantial share of failing runs at false-alarm rates comparable to output-only monitoring, and removing all internal information lowers pooled AUROC. The gain is consistent over split seeds. At the same time, a simple linear probe is as good as the hybrid, the within-condition gain of the hybrid over output-only monitoring is not distinguishable from zero, most warnings come from the injected-noise condition, and the output features add nothing to the task prior. The result for noise is consistent with the hypothesis that perturbed internal computation is visible internally, but it is also close to what the prior alone achieves, so it is weak evidence. However, on the ledger benchmark per-condition training gives no advantage, per-condition thresholds remove almost all recall, and the hybrid reacts to unseen perturbations without discriminating failure from non-failure. Together this suggests that the pooled gain there mostly reflects differences between conditions. On the public benchmark the picture is different: with a trace-level label, hidden-state monitors beat output-only monitoring clearly (probe {{x_gsm_auc_C2}} and hybrid {{x_gsm_auc_E}} against {{x_gsm_auc_A}}). Two differences may explain this and are not separated here: the label concerns the whole trace, so the state of the prompt and the first steps can already encode the difficulty of the question, and failures are far more frequent (prevalence {{x_gsm_prev}} of rows). The result therefore supports internal information about eventual correctness, in line with the probe literature [@zhang2025rm; @david2025], but not yet precise step-level forecasting. We do not claim that the signals reveal a latent cognitive state; they are statistical precursors of verified failure in one controlled setting.

# Limitations and threats to validity
*Model and access.* One small open model with fully accessible hidden states was used; other models and closed models with no activation access may behave differently, and signals such as norms and cosine drift are architecture-specific. *Task and labels.* The benchmark is synthetic and the labels are exact for this task, but real failures (factual errors, unfaithful reasoning) are harder to verify and may not show the same precursors; the controlled noise perturbation is detectable by construction. *Confounds.* Step index, chain length and difficulty predict failure, which is why the prior-only monitor is included, and the pooled AUROC mixes conditions. *Legitimate computation.* An unsupervised detector cannot tell a different but valid computation from a degraded one; the weak results of the unsupervised monitors are consistent with this. *Calibration and false alarms.* Thresholds calibrated on a pooled validation split did not transfer to the test split or to individual conditions; run counts are modest (61 test runs per condition) and some cells are small (for example six healthy noise runs). *Supervision.* The supervised monitors need failure labels and a healthy reference, and a model update or a prompt change could invalidate both. *Process.* The noise level was chosen from small pilot runs and turned out too strong; the context condition was shortened for memory reasons; one implementation error was found and fixed before the final run; one ablation variant was added after the first results; intervals were not corrected for multiple comparisons. Five split salts were used in an extra experiment but the main numbers use one split, and the model decoding is deterministic. A second, larger model could not be run because the 8 GB laptop was memory-starved (a 1.5-billion-parameter model made no progress), and a 360-million-parameter alternative failed 94 percent of even the easy runs in a pilot, so cross-model generalisation is untested; the public benchmark uses a trace-level label and one prompt format. Finally, detecting an observable precursor of verified failure is not a proof of a latent cognitive state or of causal mechanism, and the monitor assumes that the prefix before the alarm is correct, which a deployed system does not know.

# Conclusion
In a controlled multi-step benchmark with exact step verification, hidden-state and related signals forecast the next verified failure of a small language model better than output-level signals at the pooled level, and on a public mathematics benchmark they predict a wrong final answer much better than output-level signals, with AUROC {{auroc_E}} for a hybrid monitor and {{auroc_C2}} for a linear probe against {{auroc_A}} for output-only monitoring. The advantage is stable over split seeds but is not shown within individual conditions or on unseen perturbations, the hybrid does not beat the probe, the unsupervised healthy-baseline detectors are weak, and a single pooled alarm threshold transfers poorly between conditions. The contribution is a reproducible evaluation formulation and an honest measurement, not a new detector. Next steps are evaluation with a second and larger model on step-verifiable public benchmarks, per-condition or adaptive threshold calibration, comparison with Bayesian change-point detection and sampling-based uncertainty, and tests with other perturbation mechanisms.

#! Conflicts of Interest
[To be completed by the authors.] The authors declare no conflict of interest, or disclose any conflicts here.

#! Author Contributions
[To be completed by the authors. No author information was supplied for this draft.]

#! Acknowledgments
[Funding information to be supplied by the authors.] An AI coding assistant (Claude, Anthropic) was used to draft code, analysis scripts, figures and text under the direction of the authors. The authors are responsible for verifying all content, results and references.

#! Data and Code Availability
The benchmark generator, code, configurations and result files are in the project folder accompanying this manuscript. Because the journal does not accept manuscripts that are publicly available in any form before submission, the repository is not public and will be released after acceptance or made available to reviewers on request. Model weights are available from their original source under their licence.

#REFS
