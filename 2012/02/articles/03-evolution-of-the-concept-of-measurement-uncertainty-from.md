---
pubid: OIML Bulletin 2012-02-03
issue: 2012/02
seq: 3
title: Evolution of the concept of measurement uncertainty - From errors to probability
  density functions
authors:
- Walter Bich and Willem Kool
lang: en
kind: article
era: digital-pdf
figures:
- file: figures/fig-p012-01.png
  page: 12
  bbox:
  - 550.0
  - 1512.0
  - 883.0
  - 1931.0
  width_px: 205
  height_px: 265
  extraction_method: embedded_xobject
  pixel_width: 205
  pixel_height: 265
  effective_dpi: 149.64
  source_pixel_width: 205
  source_pixel_height: 265
  source_dpi: 149.64
- file: figures/fig-p012-02.png
  page: 12
  bbox:
  - 1001.0
  - 1513.0
  - 1334.0
  - 1936.0
  width_px: 205
  height_px: 265
  extraction_method: embedded_xobject
  pixel_width: 205
  pixel_height: 265
  effective_dpi: 149.64
  source_pixel_width: 205
  source_pixel_height: 265
  source_dpi: 149.64
source_pdf: oiml_bulletin_apr_2012.pdf
series_continuation: false
---

# Evolution of the concept of measurement uncertainty - From errors to probability density functions

**Walter Bich and Willem Kool**

Th eme : Ev o l v i n g Co n c e p ts i n M e t r o l o g y Measurement, properties and quantities The latest edition of the International Vocabulary of Metrology (VIM) [1] defines ‘measurement’ as the “process of experimentally obtaining one or more quantity values that can reasonably be attributed to a quantity” and ‘measurand’ as the “quantity intended to be measured”. The definition of ‘quantity’ is: “property of a phenomenon, body or substance, where the property has a magnitude that can be expressed as a number and a reference”. The concepts ‘property’ and ‘reference’ have not been defined, although ‘reference’ is discussed in a note to the definition of ‘quantity’. This note reads: “A reference can be a measurement unit, a measurement procedure, a reference material, or a combination of such”.

Most (legal) metrologists will think of ‘quantity’ as something for which a measurement unit exists.

A ‘measurement unit’ according to the VIM is a “real scalar quantity, defined and adopted by convention, with which any other quantity of the same kind can be compared to express the ratio of the two quantities as a number”. This does not work for properties such as hardness or color. However, hardness and many other properties are also considered “measurable” in the sense that it is possible to establish a total ordering relation (by magnitude) following a conventional procedure (the reference). Such quantities are named ‘ordinal quantities’. Differences and ratios of ordinal quantities have no physical meaning.

This feature does not prevent National Metrology Institutes (NMIs) from carrying out comparisons on hardness measurement capabilities. A comparison implies the determination of a reference value, typically some kind of mean, and of the deviation, i.e. the difference of each participant’s result with respect to the reference value. In addition, standard deviations are routinely calculated by each individual NMI and by the pilot laboratory to evaluate the uncertainty associated with each individual result and with the reference value, respectively.

It should be noted here that these algebraic operations are applied to the results of measurements of the same measurand. While it is understandable that the results of two measurements of the hardness of the same object may differ by, say, 2 HRC, claiming that a knife blade is 2 HRC harder than another does not have a similarly unambiguous quantitative meaning.

A warning about the meaning of means and standard deviations had already been formulated in 1946 by the psychologist S.S. Stevens in his pioneering study [2], in which he established a classification of “scales of measurement” still widely adopted.

In modern language (and in the VIM) ‘property’ is a superordinate concept, of which ‘quantity’ is a subordinate. Quantities constitute the subset of properties having a magnitude, which can be “measured” by using ratio, interval or ordinal scales, according to Stevens’ classification. Stevens’ “absolute scale” may be considered as a special case of the ratio scale, where the “unit” is “1” (counting). Stevens’ classification is completed by the “nominal scale” where the order of the classes (numbers or names, e.g. “Alan”, “John”, “Pierre”) does not relate to any intrinsic characteristic of the property itself (in this example “name of a person”). Although the individual names of a group of people may be presented in alphabetical order, this order does not represent any kind of “magnitude”, or relative importance. The property “name of a person” is thus a ‘nominal property’.

The definition of ‘measurement’ in the VIM has a note that reads: “Measurement does not apply to nominal properties”, to stress that, in order to perform a measurement, it is necessary that the measurand be a quantity, i.e. a property with a magnitude.

Quantity values and true value In classical physics a quantity involved in a physical system is traditionally believed to have a unique value. To characterize this value, the qualifier “true” is usually CONCEPTS IN METROLOGY Evolution of the concept of measurement uncertainty From errors to probability density functions WALTER BICH, ISTITUTO NAZIONALE DI RICERCA METROLOGICA (INRIM), TORINO, ITALY WILLEM KOOL, BUREAU INTERNATIONAL DE MÉTROLOGIE LÉGALE (BIML), PARIS, FRANCE This paper is based on “From errors to probability density functions - Evolution of the concept of measurement uncertainty” by Walter Bich, which will be published in a forthcoming issue of IEEE Transactions on Instrumentation and Measurement. © 2012 IEEE

concept of ‘reference quantity value’ is used instead of ‘true quantity value’.

The next step was to try to quantify the closeness of the measurement result to the “true” value. A problem in that respect is that, if the measurement error were known, even approximately, it could be combined with the measurement result to obtain a better value. This is an apparently naïve concept, but it is one of the pivotal ideas in the modern views on uncertainty, and will be discussed to a deeper extent. In any case, since the true error is unknown, the only possible measure for the closeness of the measurement result to the true value of the measurand is of probabilistic nature.

According to the currently leading views, a measurement aims to improve the state of knowledge about the measurand. Uncertainty can be viewed as the logical reciprocal of that state of knowledge. The better we know the measurand, the smaller is the uncertainty. As the state of knowledge on a quantity value improves, the interval within which the quantity value is believed to lay narrows.

Indirect measurement Most measurements are indirect, which means that the measurand is not observed directly but is a function of other quantities which are measured or observed. The measurement error then becomes a function of the errors of the quantities actually measured/observed. The approach adopted in the GUM, for instance, is to assign a probabilistic measure (standard deviation) to each component of uncertainty and combine the standard deviations of the components to arrive at a standard deviation for the uncertainty of the measurement result. Random and systematic errors The approach adopted in the GUM works well for random errors and there is no novelty in using it. The problem arises with systematic errors, for which no specific propagation rule is known. Should such a rule exist, a further problem is how to combine the two types of errors. The solution to this problem provided in the GUM is based on a simple consideration. If a systematic error is identified, it must be possible to estimate its value. This is known as “bias”.

The common procedure was (and sometimes still is) to include bias in the uncertainty budget. However, bias is not an uncertainty component, but a contribution to the measurement estimate and should be included in the measurement evaluation model, with the appropriate sign, as a correction. However, biases, sometimes in the form of an “educated guess”, themselves typically have adopted. There is a long debate about the use of this qualifier.

In the second edition of the VIM, the idea already existed that more than one true value might be possible for a quantity depending on how well the quantity is defined. This idea is put forward more explicitly in the current, third edition of the VIM, according to which, in general, there exists a whole set of true values for a measurand. The set should account for the so-called ‘definitional uncertainty’, defined as: “component of measurement uncertainty resulting from the finite amount of detail in the definition of a measurand”. The concept of definitional uncertainty has its merits, but it represents a difficulty, not only for the conceptual scheme of uncertainty evaluation, but also for practical measurements. Fortunately, a note to the definition of ‘true quantity value’ in the VIM reads: “When the definitional uncertainty associated with the measurand is considered to be negligible compared to the other components of measurement uncertainty, the measurand may be considered to have an “essentially unique” true quantity value. This is the approach taken by the Guide to the expression of uncertainty in measurement (GUM) [3] and associated documents, where the word “true” is considered to be redundant. One can think of many examples where the measurand is not very well defined. For instance: the measurand “atomic weight of carbon” will vary according to the isotopic composition of the sample and “distance between Paris and Rome” depends on which representative points are chosen in both cities for the measurement.

The GUM states: “This guide is primarily concerned with the expression of uncertainty in the measurement of a well-defined physical quantity – the measurand – that can be characterized by an essentially unique value. If the phenomenon of interest can be represented only as a distribution of values, or is dependent on one or more parameters, such as time, then the measurands required for its description are the set of quantities describing that distribution or that dependence”. In other words: the GUM recognizes “definitional uncertainty”, but does not provide explicit guidance on its evaluation, nor a specific example. The application of the GUM requires a well-defined measurand.

Error and uncertainty Historically, performing a measurement has been viewed as the task of trying to find a numerical value as close as possible to the (unknown) “true” value of a measurand. The difference between the two values is the ‘measurement error’. However, since the “true” value is unknown, in the definition of ‘measurement error’, the Th eme : Ev o l v i n g Co n c e p ts i n M e t r o l o g y

Th eme : Ev o l v i n g Co n c e p ts i n M e t r o l o g y physicists and, in particular, metrologists received was essentially frequentist, so that, for them, it was not easy to accept the “novel” and sometimes counterintuitive Bayesian interpretation.

Apparently, the concept of ‘true value’ seems to be incompatible with that of ‘random quantity’ from a philosophical or logical point of view. However, from a practical point of view these concepts are not incompatible at all. In practice, we can consider π to be a random variable, because our knowledge about its value is incomplete. Nevertheless, there is no doubt that its value is a real (as yet unknowable) number.

Therefore, the question of whether ‘true value’ and ‘error’ are logically valid concepts or not, is immaterial to the development of a formally correct uncertainty theory. Deciding whether π is a random quantity or has a true value with an associated PDF describing the state of knowledge on it, may be a crucial philosophical problem, but for a practitioner who needs sound uncertainty evaluations, it is little more than a matter of taste.

An uncertain uncertainty When PDFs are used to model the state of knowledge on a quantity, their variances (more precisely, their positive square roots, or standard deviations) can be used as the measure of uncertainty. This is the method prescribed by the GUM and allows using the same laws of propagation for all input errors, thus arriving at a unique statement of uncertainty for the measurand. The GUM gives some guidance on the assignment of PDFs and on the calculation of the corresponding variances in a number of common situations.

The variance obtained from a sample of indications and that of a PDF assigned to an input quantity, however, differ in an important feature. The former is an estimate of the true population variance and has an “uncertainty” depending on the sample size, measured by its “degrees of freedom”3. This means that the variance of the measurand (i.e. the measurement uncertainty) itself becomes uncertain.

associated uncertainties that should be treated in the same way as uncertainties for random errors. According to the GUM, “objective” estimates and those based on educated guess have the same dignity, the only measure about their value being the uncertainty.

Because random errors are viewed as a population (typically Gaussian), statistical tools may be used to assign an uncertainty measure. This will not work for bias uncertainty because there is no population behind a systematic error. If statistics does not work with systematic errors, probability does or, at least, one of its many interpretations. This interpretation goes under the generic term “Bayesian”1, in contrast with the “frequentist” attitude.

In the Bayesian interpretation, random is whatever cannot be known exactly and the state of knowledge on a quantity, whether coming from experiment or from other sources, including subjective judgment, is modeled by a probability density function, or PDF2.

Almost everything is random, according to this view. For example: although we can write the value of π with an enormous number of digits, our knowledge on it is incomplete. This incomplete knowledge is expressed by a (very narrow) PDF, so that π is considered as a random variable.

The advantage of the Bayesian interpretation over the frequentist viewpoint is that all uncertainty components can be treated in the same way, because they have the same probabilistic nature. As a consequence, whereas it is meaningful to distinguish between random and systematic error, the same distinction does not apply to uncertainties.

Incompatible concepts At the time when Bayesian concepts of probability were introduced in measurement, the concept of ‘true value’ became the subject of severe criticism. The approach based on ‘true value’ and ‘error’ was questioned as being based on unknowable quantities, i.e. idealized concepts. The very terms were almost banned from the literature and whoever dared to use them was considered suspiciously as a supporter of old ideas. At that time (and often still today) the statistical education that

## 1 See: http://en.wikipedia.org/wiki/Bayesian_probability

## 2 A probability density function (PDF) is a function that describes

the relative likelihood for a random variable to take on a given value. The probability for the random variable to fall within a particular region is given by the integral of this variable’s density over the region. The probability density function is nonnegative everywhere, and its integral over the entire space is equal to one. [source: Wikipedia]

## 3 A common way to think of degrees of freedom is as the number

of independent pieces of information available to estimate another piece of information. More concretely, the number of degrees of freedom is the number of independent observations in a sample of data that are available to estimate a parameter of the population from which that sample is drawn. For example, if we have two observations, when calculating the mean we have two independent observations; however, when calculating the variance, we have only one independent observation, since the two observations are equally distant from the mean. [source: Wikipedia]

To mitigate the inconsistency implied in mixing sample variances and PDF variances, in the GUM, the latter are artificially reduced to estimates by attaching a degrees of freedom to them. This is not done in the main body of the GUM, but in its annex G, where the expanded uncertainty, an uncertainty measure based on standard uncertainty but different from it (and more useful to end users) is discussed. The argument adopted is that the assigned PDF may not be totally reliable, hence the need to attach degrees of freedom to its variance. In this way, the two existing views in the GUM are reconciled by steering the Bayesian view toward the frequentist. It will be seen in a moment that the opposite steering is now preferred.

A certain uncertainty An uncertainty affected itself by uncertainty implies the idea of a true, unknowable uncertainty. The uncertainty of the measurand would be just an estimate of this true uncertainty. This viewpoint is certainly respectable, but in recent years has been more and more criticized. In addition, the attachment of degrees of freedom to PDF variances looks unconvincing.

The Bayesian paradigm provides a rigorous framework in which uncertainties have no uncertainty. In it, PDFs are assigned to all input quantities to represent the state of knowledge on them, whether this knowledge comes from a sample of data or not. Let us concentrate on the former category. When knowledge comes from a sample of data m with standard deviation s, in the present GUM approach the corresponding variance is a sample variance (s2/m, called in the GUM “an experimental variance of the mean”) with a degrees of freedom one less than the number of data in the sample (v = m – 1), which estimates the variance V of the hypothetical infinite population of possible data, assumed to have, in most cases, a Gaussian distribution. In a Bayesian context, such as that adopted in Supplements 1 and 2 to the GUM [4, 5], the appropriate variance is that of a scaled and shifted Student’s t-distribution, thus avoiding the need to attach questionable degrees of freedom to PDF variances.

The Student’s t-distribution does not have a defined variance for m = 2, or m = 3. This is in agreement with common sense. Who would rely on an experimental standard deviation calculated from 2 or three observations only? In such cases, it is preferable to use some prior knowledge, as recommended in the present GUM.

The advantages of the Bayesian paradigm are evident; the most striking being that the uncertainty associated with the measurand no longer has uncertainty. This point deserves a deeper discussion. The idea of a “true” uncertainty, of which that associated with a measurand would be an estimate, is not compatible with that of a single-valued measurand. However, what is in this framework the meaning of the uncertainty associated with the measurand? For example, in measurement comparisons, in which different experimenters give for the same measurand not only different estimates, but also different uncertainties, which interpretation has to be given to them? In the authors’ opinion, the answer lies in the subjectivity of the concept. Each experimenter declares through the uncertainty his personal state of knowledge on the measurand, gathered by means of the specific experiment he carried out. Alternatively, one might use the expression “degree of belief” in the interval of possible values for the measurand. Both concepts, “state of knowledge” and “degree of belief”, imply a degree of subjectivity. So, the uncertainty calculated in a Bayesian framework is certain, but to some extent subjective. These are considered desirable properties.

Better measures Standard deviation is a good measure of the state of knowledge on a quantity. However, it is not sufficient in many applications, in which the user needs to establish an interval of values within which the measurand lies with a stipulated probability. This interval is known as ‘confidence interval’ in a frequentist framework (‘interval’ in the GUM) or ‘coverage interval’ in Supplements 1 and 2 to the GUM. There are subtle differences between those concepts, so that, following the recent trend, the last of them will be discussed.

A coverage interval is a fraction of the domain on which the PDF for the quantity is defined, the coverage probability being the area encompassed by the PDF and the coverage interval, the total area under the PDF being equal to one. Therefore, to specify a coverage interval at a given coverage probability, it is necessary to know the PDF. Given that the PDFs for the input quantities are assigned, the problem remains to build the PDF for the measurand from those of the input quantities.

This problem, in mathematical statistics, has a straightforward solution which, however, is almost impossible to implement analytically except in the simplest and less interesting cases. In Supplement 1 to the GUM a numerical simulation method (Monte Carlo) is adopted, which gives efficiently and consistently the PDF for the measurand, as well as the tools to build the requested coverage interval. The GUM, in annex G, also proposes a solution which, however, yields correct results under a number of conditions that limit its applicability. An important further feature of Supplement 1 is that, in it, the list of recipes for assigning PDFs to input quantities is much richer than in the Th eme : Ev o l v i n g Co n c e p ts i n M e t r o l o g y

Th eme : Ev o l v i n g Co n c e p ts i n M e t r o l o g y GUM, and based on two methods: the Bayes’ rule for knowledge based on data samples and the principle of maximum entropy4 for the other cases.

The next GUM From what has been discussed above, it might seem that the GUM is obsolete. This is not the case, as its approach works well in many cases and is so widespread that it would not be wise to abandon it. Rather, the GUM is not consistent with its Supplements, in which a Bayesian framework is adopted. Therefore, it is necessary to revise the GUM. This process is underway in the JCGM (Joint Committee for Guides in Metrology), WG 1, and will last some years. For sure the next GUM will be clearly recognizable as an evolution, rather than a revolution.

Bayes’ rule Bayes’ rule5 is a mechanism that allows building fresh knowledge on prior knowledge, thus improving the state of knowledge. This is accomplished by suitably combining the prior PDF, representing the prior knowledge about the measurand and typically broad, with experimental data to obtain a posterior PDF, representing the improved state of knowledge, typically narrower. Very solid experimental data will make the prior PDF negligible, whereas meager experimental data will add little to the existing knowledge, so that the posterior PDF will not significantly differ from the prior PDF.

As an example, consider a 1 kg mass standard to be calibrated on a high accuracy balance. The manufacturer of the standard claims that it belongs to OIML class E2, for which the maximum permissible error is ± 1.6 mg. The natural choice to encapsulate this knowledge in a suitable prior PDF is a uniform PDF, centered at 1 kg and of width 3.2 mg. If the calibration yields an estimate with an uncertainty of, say, 10 µg, it is intuitive that prior knowledge will have virtually no effect, so that the use of Bayes’ rule will almost coincide with a traditional procedure in which prior knowledge is ignored. The situation changes in the case of a recalibration of a standard, for which a prior estimate is available with an uncertainty much better than that provided by current calibration. In that case, the fresh information is negligible compared to prior knowledge, and the calibration can at most be viewed as a stability check for the standard.

The implementation of Bayes’ rule was discouraged in practical measurements until some ten years ago due to computational difficulties. Then, a numerical simulation technique, known as Markov Chain Monte Carlo (or MCMC) came to solve magically computational issues. With it, prior knowledge of any of the involved quantities, including the measurand, can be incorporated in the mathematical model in a straightforward and elegant way. This fully Bayesian inference is already adopted in many fields, from geology to meteorology, but is comparatively little known in metrology.

## Conclusion

In this paper we considered some of the basic concepts in metrology (‘measurement’, ‘quantities’, ‘quantity value’, ‘true value’, …) and looked at how the concept of ‘measurement uncertainty’ has evolved from the concept of ‘error’ (as the difference between an observed quantity value and a “true” quantity value) to that of a measure based on probability. Currently we appear to be in a transition from a frequentist to a Bayesian attitude in which we describe our “state of knowledge”, or “degree of belief” by a probability density function (PDF). The revision of the GUM, currently underway in JCGM/WG 1, will be a further milestone in this process.

Rather than a new concept which is incompatible with that based on ‘error’ and ‘true value’, an uncertainty evaluation based on PDFs describing our state of knowledge about a quantity, should be seen as a natural evolution from those concepts.

## Acknowledgment

This article is an adaptation of “From errors to probability density functions- Evolution of the concept of measurement uncertainty” by Walter Bich, which will be published in a forthcoming issue of IEEE Transactions on Instrumentation and Measurement. The authors thank IEEE for allowing publication in the

## 4 In Bayesian probability theory, the principle of maximum

entropy is an axiom. It states that, subject to precisely stated prior data, which must be a proposition that expresses testable information, the probability distribution which best represents the current state of knowledge is the one with largest information content [source: Wikipedia].

5 See: http://en.wikipedia.org/wiki/Bayes_rule.

[3] BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML, Guide to the expression of uncertainty in measurement (GUM), JCGM 100:2008. Published by the OIML as OIML G 1-100:2008 (Available for download at: http://www.oiml.org/publications/).

[4] BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML, Evaluation of measurement data – Supplement 1 to the “Guide to the expression of uncertainty in measurement” – Propagation of distributions using a Monte Carlo method, JCGM 101:2008. Published by the OIML as OIML G 1-101:2008 (Available for download at:

http://www.oiml.org/publications/).

[5] BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML, Evaluation of measurement data – Supplement 2 to the “Guide to the expression of uncertainty in measurement” – Extension to any number of output quantities, JCGM 102:2011.

Published by the OIML as OIML G 1-102:2011 (Available for download at:

http://www.oiml.org/publications/).

a member (WK) of the Joint Committee for Guides in Metrology (JCGM) Working Group 1 (GUM). The opinions expressed in this paper do not necessarily represent the views of this Working Group.

The authors gratefully acknowledge the colleagues of JCGM/WG 1 for fruitful general discussion, which contributed to form their views on the subject.

## References

[1] BIPM, IEC, IFCC, ILAC, ISO, IUPAC, IUPAP and OIML, International vocabulary of metrology – Basic and general concepts and associated terms (VIM), 3rd edition, JCGM 200:2012. Published by the OIML as OIML V 2-200:2012 (Available for download at:

http://www.oiml.org/publications/).

[2] S.S. Stevens, “On the theory of scales and measurements”, Science 103, no. 2684, pp. 677-680, June 1946.

Th eme : Ev o l v i n g Co n c e p ts i n M e t r o l o g y The Authors Walter Bich Willem Kool

![](../figures/fig-p012-01.png)

![](../figures/fig-p012-02.png)
