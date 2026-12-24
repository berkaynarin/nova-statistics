# Hypothesis test

## Method

In Table 5, NOVA 3 and NOVA 4 are close to each other in every feature, and their largest difference is in sugars. We used a t-test to check if the mean sugar content of the two classes is equal. Our hypotheses are:

- $H_0$: the mean sugar content of NOVA 3 and NOVA 4 is equal ($\mu_3 = \mu_4$).
- $H_1$: the means are different ($\mu_3 \neq \mu_4$).

We took 36 random products from NOVA 3 and 64 from NOVA 4 out of the clean data. We used Welch's t-test [13], because it does not need equal variances in the two classes. The significance level is 0.05. The t-test assumes that the sample means are approximately normally distributed. Sugars are right-skewed, but both samples have more than 30 products, so we accepted this assumption.

## Result

**Table 10.** Sugar content (g per 100 g) of the two samples, and the mean of all products in each class.

| | Products | Mean | Standard deviation | Mean of the whole class |
| --- | ---: | ---: | ---: | ---: |
| NOVA 3 | 36 | 3.60 | 6.16 | 7.45 |
| NOVA 4 | 64 | 14.05 | 17.72 | 16.35 |

The test gives t = −4.28 with 85.8 degrees of freedom and p = 0.00005. The p-value is smaller than 0.05, so we reject $H_0$. The mean sugar content of the two classes is different, and it is higher in NOVA 4 (Table 10). The difference between the samples is 10.45 g. Between the whole classes it is 8.90 g, so the samples show a slightly larger difference, but in the same direction.

This result does not mean that sugars can separate the two classes. The test only compares the means, and products of the same class can be very different from each other. The standard deviation of the NOVA 4 sample (17.72 g) is larger than the difference between the two means. This agrees with the Fisher distance of sugars, which is only 0.088 (Table 5), and with the previous sections, where NOVA 3 and NOVA 4 were always mixed.

## References

13. Welch, B. L. (1947). The generalization of 'Student's' problem when several different population variances are involved. *Biometrika*, 34(1–2), 28–35.
