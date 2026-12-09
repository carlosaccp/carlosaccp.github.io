---
layout: archive
title: "Columbia Stats Student Seminar 2026-27"
permalink: /columbia-stats-student-seminar-2026-27/
author_profile: true
---

{% include base_path %}

<style>
.abstract-toggle {
  cursor: pointer;
  transition: color 0.15s ease;
}

.abstract-toggle:hover {
  color: #75AADB;
  text-decoration-thickness: 2px;
}

.title-label {
  font-weight: normal;
  color: #777;
}
</style>

I am an organiser of the Columbia Stats Student Seminar during the 2026/27 academic year, alongside [David Metrick](https://stat.columbia.edu/people/name/david-metrick/). The seminar takes place every Wednesday from 12PM-1PM in the Statistics department. If you're interested in attending or giving a talk, please feel free to reach out via email.

# Seminar Schedule

## September 16, 2026: [Cindy Rush](https://www.columbia.edu/~cgr2130/)
### Title: <span style="font-weight: normal;">Spectral Geometry and the Limits of Convex Regularization in High-Dimensional Regression</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>

In this talk I will demonstrate how the spectrum of a high-dimensional design controls the best asymptotic risk achievable by convex regularization. For iid Gaussian designs, Celentano and Montanari (2022) established a related convex lower bound, but the spectral shape is then fixed by the sample-to-dimension ratio. We instead study right-rotationally invariant designs with an otherwise arbitrary limiting squared-singular-value distribution. Our main result shows that every estimator in a broad class of separable convex penalized least-squares procedures has asymptotic mean-squared error at least that of a corresponding Bayes message-passing estimator. The resulting lower bound depends on the full spectrum, not only on the sample-to-dimension ratio or average measurement strength. In particular, at fixed average measurement strength, a mean-preserving spread of the squared singular values worsens the best possible convex risk: weakly measured directions are more damaging than strongly measured directions are beneficial. I will explain the main ideas behind this spectral comparison and how vector approximate message passing separates the effects of the signal prior from those of the design spectrum. This is joint work with <a href="https://stat.columbia.edu/department-directory/current-phd-students/name/audrey-yang/">Audrey Yang</a> and <a href="https://stat.columbia.edu/department-directory/current-doctoral-students/name/baichen-tan/">Baichen Tan</a>.

</details>

**Food:** Massawa

---

## September 23, 2026: [Jeremy Shen](https://jeremyshen.com/)
### Title: <span style="font-weight: normal;">Three Statistical Problems in Finance</span>

<details>
<summary class="abstract-toggle"><u>Abstract
</u></summary>
We introduce three high-level statistical problems in quantitative finance. These problems will be motivated by tracing our roots back to modern portfolio theory along with its main economic and statistical critiques. For each of the problems, we will sketch approaches to its modeling, and highlight particularities that make the modeling process different from other more commonly-discussed applications of statistics. The contents of this talk will be based on public domain work.
</details>

**Food:** Han Dynasty

---

## September 30, 2026: [Steven Campbell](https://www.stevenacampbell.com/)
### Title: <span style="font-weight: normal;">Statistical Embeddings and Sequential Inference for Win-Martingales</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
<p>An evolving probability for a binary event is naturally modeled as a bounded (so-called “win-”) martingale. Motivated by prediction markets and recent work on Aldous’ "<a href="https://arxiv.org/abs/2305.14037">most exciting game</a>," we consider two questions. Can a given win-martingale be realized as the exact Bayesian posterior of a sequential experiment? And, if observing the process is costly, when should a decision maker stop and make a prediction?</p>

<p>We answer both questions for a broad class of martingale diffusions with separable volatility. We construct an explicit binary diffusion experiment whose posterior has the prescribed dynamics and show that the optimal strategy for a large class of sequential decision problems is to stop and predict according to two time-dependent thresholds. For this class of problems, we establish regularity and a unique integral equation characterization of the resulting stopping boundaries, and illustrate how the rate of information arrival can produce shrinking, expanding, or nonmonotone continuation regions. This is joint work with Karl Kristian Engelund (University of Copenhagen.)</p>

</details>

**Food:** Dig Inn

---

## October 7, 2026: [Shunan Sheng](https://scholar.google.com/citations?user=GdfBESAAAAAJ&hl=en)
### Title: <span style="font-weight: normal;">Stability, instability, and extensions of variational inference</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
<p>Variational inference (VI) is a popular alternative to Markov chain Monte Carlo (MCMC) for approximating high-dimensional target distributions. At its core, VI approximates a high-dimensional target distribution—typically specified via an unnormalized density—by a simpler variational family. Despite its empirical success, the theoretical properties of variational inference have only recently begun to be understood.
In the first part of the talk, I will discuss the robustness of mean-field variational inference (MFVI) through the lens of optimal transport. We aim to answer the following question: How sensitive are variational solutions to small perturbations of the target measure arising from changes in the underlying statistical model, likelihood, or prior? The main message is that stability depends sharply on the geometry of the target distribution. When the target is strongly log-concave, MFVI is quantitatively stable under perturbations of the target measure, yielding robustness guarantees for approximate Bayesian inference. In contrast, even simple non-log-concave targets, such as mixtures of two Gaussians, can cause MFVI to exhibit an instability known as mode collapse, revealing a fundamental lack of robustness to multimodality.</p>
<p>In the second part of the talk, I will present our work on the statistical and computational theory of a class of structured variational inference methods in which the variational family consists of all star-shaped distributions. We establish quantitative approximation guarantees and provide a polynomial-time algorithm for solving the VI problem when the target distribution is strongly log-concave. We also discuss concrete examples, including generalized linear models with Gaussian likelihoods.
This talk is based on joint work with Bohan Wu, Alberto González-Sanz, Marcel Nutz, Sinho Chewi, Binghe Zhu, and Aram Pooladian.</p>
</details>

**Food:** Claire's Kitchen Café

---

## October 14, 2026: [Ivan Corwin](https://www.math.columbia.edu/~corwin/), [Chris Harshaw](https://www.chrisharshaw.com/), [Marcel Nutz](https://www.marcelnutz.com/), [Tian Zheng](https://sites.stat.columbia.edu/tzheng/author/tian-zheng/)
### Title: <span style="font-weight: normal;">Panel on Stat PhD and AI</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
An interactive discussion on what our Stat PhD should look like in the presence of AI.
</details>

**Food:** Chipotle

**This week the seminar will be held in SSW room 903**

---

## October 21, 2026: [Chris Harshaw](https://www.chrisharshaw.com/)
### Title: <span style="font-weight: normal;">Minimax Rates for Estimating Causal Effects in Network Experiments</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
Network experiments are used throughout the social and medical sciences to investigate causal effects under the presence of interference. While a large body of work has developed improved statistical procedures, the fundamental limits of statistical estimation in these settings is less well understood. In this talk, I will introduce a design-based theory of minimax risk for network experiments under an arbitrary neighborhood interference model. Our notion of minimax risk describes the optimal precision among all statistical procedures for investigating a particular causal effect on the observed interference network. We show that the minimax risk is a function of the corresponding conflict graph, which captures inherent unobservability of estimand-relevant potential outcomes given the observed interference network. Our main contribution is a series of upper and lower bounds on the minimax rate in terms of local and global connectivity properties of the conflict graph. To illustrate their utility, we apply these general results to obtain minimax analyses for two commonly studied effects: the direct treatment effect and global average treatment effect.
</details>

**Food:** Milano Market

---

## October 28, 2026: [Alan Gelfand](https://stat.duke.edu/research/gelfand) (Duke)
### Title: <span style="font-weight: normal;">Spatial and Spatio-temporal Modeling for Beta Diversity</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
<p>Turnover, or change in the composition of species over space and time, is one of the primary ways to define beta diversity. Inferring what factors impact beta diversity is important not only for understanding biodiversity processes but also for conservation planning. A popular approach to understanding the drivers of compositional turnover is generalized dissimilarity modeling (GDM). However, the current GDM approach has several limitations. We provide an alternative approach that remedies these issues. In particular, we propose a model with a flexible mean function, complex spatial and spatio-temporal random effects that capture dependence unaccounted for by explanatory variables, and heterogeneous variance structure. Further, these features are offered in a model that can handle a large incidence of total dissimilarity through “1-inflation.” Such inflation would be expected in highly biodiverse areas with steep turnover gradients in space and time.</p>

<p>The models are implemented in a Bayesian framework, employing hierarchical specifications to yield full regression and spatial predictive inference, both with associated uncertainties. We illustrate the approach by examining dissimilarity in plant abundance surveys from the Greater Cape Floristic Region (GCFR) of South Africa. We model both at the species scale and the family scale, selecting the best model using out-of-sample predictive performance. Notably, the spatial random effects play a more important role in the modeling than all of the environmental variables. (This is joint work with Phil White, Henry Frye, Jasper Slingsby, and John Silander.)</p>
</details>

**Food:** Moon Kee Restaurant

---

## November 4, 2026: [Anirban Nath](https://cancerdynamics.columbia.edu/anirban_nath)
### Title: <span style="font-weight: normal;">Weighted conformal clustering</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
Clustering is a central tool for discovering latent structure in unlabeled data; yet modern clustering pipelines often end with a hard assignment of each observation to a cluster without rigorous measures of assignment uncertainty. We propose a novel weighted conformal approach for constructing valid confidence sets for cluster labels. The key difficulty is that the labels available for calibration are not observed ground-truth labels, but synthetic labels produced by a data-dependent clustering algorithm. Our method develops a conformal inference algorithm that corrects the resulting mismatch with the latent target labels through weights by formulating conformal clustering as a conditional label-distribution shift problem. We first derive an oracle procedure that attains finite-sample marginal coverage and then develop a computationally tractable and implementable version using estimated conditional label probabilities and novel augmented calibration. We show that the coverage of the estimated-weight procedure depends on the estimator, giving an explicit bound on the loss relative to the nominal level. Empirical studies demonstrate that the proposed weighted approach offers improvements over the recently proposed split conformal clustering procedure in terms of informative confidence set size, especially in nonlinear and high-dimensional clustering applications.
</details>

**Food:** Chipotle

---

## November 11, 2026: [Ioannis Karatzas](https://www.math.columbia.edu/~ik/)
### Title: <span style="font-weight: normal;">The Lacunary/Hereditary Laws of Large Numbers</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
The celebrated theorem of Komlos (1967) establishes L^1-boundedness as a sufficient condition for a sequence of measurable functions on a probability space to contain a subsequence (“lacunary” character) along which, and along whose every further subsequence ("hereditarily"), the Cesaro averages converge to a "randomized mean" in the spirit of the Strong law of Large Numbers. We provide conditions not only sufficient, but also necessary, for this result; as well as for the hereditary analogues of the Weak Law of Large Numbers, and of the Hsu-Robbins-Erdos Law of Large Numbers.  Joint work with Istvan Berkes (Budapest) and Walter Schachermayer (Vienna).
</details>

**Food:** Sapps

**This week the seminar will be held in SSW room 903**

---

## November 18, 2026: [Genevera Allen](https://genevera-allen.com/)
### Title: <span style="font-weight: normal;">Inference for Interpretable and Unsupervised Machine Learning</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
Machine learning (ML) techniques are routinely used to derive insights, drive business decisions, and make data-driven scientific discoveries. In many applications, these discoveries hinge not only on prediction accuracy, but on interpretations of fitted models and on patterns uncovered by unsupervised methods. But can we trust the insights and discoveries produced by interpretable ML and unsupervised ML? We first present results showing that such interpretations and unsupervised findings are often unreliable and substantially less stable than predictive performance. This motivates a basic question: can we combat this unreliability by developing statistical inference tools that quantify uncertainty in ML interpretations and unsupervised learning outputs? In this talk, we present two concrete examples. First, we develop valid, model-agnostic and distribution-free inference procedures for feature importance in supervised learning, providing uncertainty quantification for what a model deems "important." Second, we introduce inference for clustering, developing valid confidence sets for discovered cluster labels. Both approaches leverage ideas from conformal inference and adapt them to novel settings, offering practical tools to improve the reliability and trustworthiness of ML-driven insights.
</details>

**Food:** Sweetgreen

---

## December 2, 2026: [Graeme Baker](https://www.graeme-baker.com/)
### Title: <span style="font-weight: normal;">Traveling Waves in Rank-Based Markets</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
Rank the companies in the US stock market by size, and plot size against rank: the resulting curve has kept roughly the same shape for decades. We begin with Atlas-type models, systems of Brownian particles whose drifts and volatilities depend on their rank. We explain the condition on the drifts under which such a system settles into a stationary shape, which is a traveling wave in log size. We then modify the model to allow for births and deaths of particles at rank-dependent rates. In the large system limit, the Atlas system is described by a conservation law, and births and deaths add a reaction term. The resulting reaction-diffusion equation admits traveling wave solutions when the reaction term is bistable. In US market data the Atlas drift condition fails, but the reaction term is bistable and the traveling wave of the reaction-diffusion equation tracks the observed curve. No background in finance is assumed. Based on joint work with Caroline Smyth (Columbia College Class of 2026).
</details>

**Food:** Sapps

**This week the seminar will be held in SSW room 903**

---

## December 9, 2026: [Yisha Yao](https://yishayao.github.io/)
### Title: <span style="font-weight: normal;">Guidance-Induced Activation of Score Estimation Errors in Diffusion Models
</span>

<details>
<summary class="abstract-toggle"><u>Abstract</u></summary>
Classifier-free guidance (CFG) combines conditional and unconditional score estimates to steer diffusion sampling. In unconditional- or conditional-only diffusion, a score estimate can contain an error component that makes no instantaneous contribution to the evolution of marginals, referred to as \emph{weighted-solenoidal} component.  Since the guided density in CFG generally differs from the conditional and unconditional densities, the weighted-solenoidal error component can affect marginal evolution under guidance. We call this mechanism \emph{guidance-induced error activation}.
Using a weighted Helmholtz–Hodge decomposition, we identify the activated error field, derive an exact identity that characterizes when activation vanishes, and quantify the field’s magnitude. At each fixed noise time, the activated error field varies continuously with guidance strength. Its first-order variation in the weak sense has two contributions: one from reweighting the conditional and unconditional weighted-solenoidal errors, and the other from the change in the guided density.
For finite score errors, ODE characteristic and SDE Feynman--Kac representations connect error activation to generated densities. In the special case of Gaussian mixture, we show that the activated error can account for most of the KL divergence between learned-score and exact-score CFG sampling at large guidance strengths.
Controlled Gaussian- and Gamma-mixture experiments support our theoretical results. These findings point to a possible explanation for sample degradation at large guidance strengths. They also motivate filtering score estimates to remove its weighted-solenoidal component. Ideal filtering eliminates activation, and qualitative CIFAR-10 comparisons suggest that such filtering can help preserve object structure under strong guidance. These results identify a mechanism through which guidance changes how score errors affect CFG sampling.
</details>

**Food:** Massawa