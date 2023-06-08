# Sensitivity Analysis in Physiologically-Based Pharmacokinetic (PBPK) Modeling

Welcome to this tutorial on sensitivity analysis in physiologically-based pharmacokinetic (PBPK) modeling. The essence of PBPK models lies in their ability to anticipate drug behavior in the human body, accounting for variations in physiological, biological, and molecular properties. However, the reliability and utility of such models rest upon the robustness of their parameters. That's where sensitivity analysis comes into play.

Sensitivity analysis is a crucial method in PBPK modeling that allows us to understand how changes in model parameters can influence the model output. In essence, it gives us insights into which parameters have a significant impact on the model and which ones are less critical. By performing sensitivity analysis, we can not only enhance the credibility of our model but also identify the parameters that require precise estimation or further investigation.

This tutorial is designed for both beginners and intermediate users who have a basic understanding of pharmacokinetics and PBPK modeling. We'll begin by introducing the concept of sensitivity analysis and why it's crucial in PBPK modeling. We'll then delve into various methods of performing sensitivity analysis, ranging from simple univariate approaches to more sophisticated global methods. We'll also discuss how to interpret the results from these analyses to refine your PBPK model and validate its predictive power.

Finally, we'll provide hands-on examples using common software tools in the field, and walk through the process of conducting a sensitivity analysis on a typical PBPK model. We believe that through this practical approach, you'll gain a solid grasp of this essential aspect of PBPK modeling, enabling you to make more informed decisions in your research or pharmaceutical development processes.

Stay tuned for a comprehensive journey through the intricacies of sensitivity analysis in PBPK modeling, and we hope you'll find this tutorial both informative and practical.

## An Introduction to Global Sensitivity Analysis Using Latin Hypercube Sampling

As we delve deeper into sensitivity analysis, we encounter various techniques for conducting these analyses. Among them, one technique particularly stands out for its efficiency and accuracy when dealing with high-dimensional models such as PBPK models - the global sensitivity analysis using Latin Hypercube Sampling (LHS).

1. Global Sensitivity Analysis

Unlike local sensitivity analysis, which explores the impact of one parameter at a time while holding others constant, global sensitivity analysis investigates the influence of all parameters, over their entire range, considering their interactions. It provides a holistic view of how parameter uncertainties contribute to the model output variability. This global approach is critical in complex PBPK models where parameters often interact and influence each other, leading to non-linear, non-additive effects.

2. Latin Hypercube Sampling (LHS)

One of the challenges in global sensitivity analysis is the selection of parameter sets that provide a thorough exploration of the parameter space. For complex models with a high number of parameters, the volume of the parameter space increases exponentially, rendering many sampling techniques inefficient.

Latin Hypercube Sampling (LHS) addresses this challenge. LHS is a stratified sampling method that ensures a more thorough and efficient exploration of the parameter space, reducing the computational burden compared to traditional methods. It operates by dividing the distribution of each parameter into equally probable intervals, or strata. A sample is then randomly drawn from each stratum, and the selected samples from each parameter are combined into sets in such a way that every parameter set contains exactly one randomly chosen value from each parameter. This strategy ensures that the entire range of each parameter is covered, leading to a well-distributed sample of the parameter space.

Applying LHS to global sensitivity analysis in PBPK models offers multiple benefits. It reduces the risk of overlooking important regions of the parameter space and provides a more robust estimate of how parameter uncertainties influence model output. Moreover, it helps in identifying which parameters drive the model behavior, thereby aiding in model refinement and optimization.

In the following sections of this tutorial, we'll explore how to implement global sensitivity analysis using Latin Hypercube Sampling in a PBPK model context, with hands-on examples and best practices for interpretation of results.

## Interpreting Global Sensitivity Analysis Results using Partial Correlation Coefficients

After carrying out a global sensitivity analysis using Latin Hypercube Sampling (LHS), the subsequent step involves interpreting the results. One of the powerful techniques for this purpose is the use of partial correlation coefficients.

1. Understanding Partial Correlation Coefficients

Partial correlation is a measure of the relationship between two variables while controlling for the effect of one or more additional variables. In the context of PBPK modeling, a partial correlation coefficient measures the relationship between a model parameter (input variable) and the model output, while controlling for all other parameters.

2. Interpreting Partial Correlation Coefficients in Sensitivity Analysis

Partial correlation coefficients can be used to rank the parameters according to their influence on the output. A high absolute value of the partial correlation coefficient for a parameter indicates that it has a substantial influence on the model output. If the coefficient is positive, it means that the parameter and the output are positively correlated (as the parameter increases, so does the output), and if it's negative, they are inversely correlated.

Furthermore, the sign of the coefficient can provide insights into the direction of the relationship. If the coefficient is positive, it implies that as the parameter value increases, the output increases. On the other hand, a negative coefficient signifies an inverse relationship, meaning that as the parameter value increases, the output decreases.

3. Advantages and Limitations

Using partial correlation coefficients to interpret the results of a global sensitivity analysis can provide a robust way of understanding the interplay between various parameters and the output. However, it assumes a linear relationship between the parameters and the output. This assumption might not hold in complex PBPK models where parameters can interact in a nonlinear or non-monotonic fashion.

4. Practical Application

In the next part of this tutorial, we will walk through a practical example of conducting a global sensitivity analysis in a PBPK model using Latin Hypercube Sampling. We will then illustrate how to calculate and interpret partial correlation coefficients to identify the key parameters driving model output variability.

Remember, the goal of sensitivity analysis is not merely to generate data but to enhance the model by understanding the implications of the results. Thus, careful interpretation is crucial to refining your PBPK model and improving its predictive performance.

## Example 

### Full PBPK with reabsorption of drugs in kidney:

<img width="734" alt="image" src="https://github.com/DynaSim/DynaSim/assets/2042377/1e6ecd1d-0dd0-42e8-8db4-38d07e56979b">

References:
* Primary Source: Scotcher, D., Jones, C., Rostami-Hodjegan, A., & Galetin, A. (2016). Novel minimal physiologically-based model for the prediction of passive tubular reabsorption and renal excretion clearance. European Journal of Pharmaceutical Sciences, 94, 59–71. https://doi.org/10.1016/j.ejps.2016.03.018 
* Secondary Source: Huang, W., & Isoherranen, N. (2018). Development of a Dynamic Physiologically Based Mechanistic Kidney Model to Predict Renal Clearance. CPT: Pharmacometrics & Systems Pharmacology, 7(9), 593–602. https://doi.org/10.1002/psp4.12321 
* Whole-body PBPK: Tsamandouras, N., Kostrezewski, T., Stokes, C.L., Hughest, D.J., & Cirit, M. (2018). Quantitative Assessment of Population Variability in Hepatic Drug Metabolism Using a Perfused Three-Dimensional Human Liver Microphysiological System. Journal of Pharmacology and Experimental Therapeutics, 360, 95-105. http://dx.doi.org/10.1124/jpet.116.237495

