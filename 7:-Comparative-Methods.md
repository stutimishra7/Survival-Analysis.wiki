Comparative methods help evaluate the performance of a new algorithm against existing or established methods. This comparison helps to gauge how well their approach performs in relation to established baselines, which is crucial for assessing advancements. This aids in validating the effectiveness of new techniques by comparing against known methods through which we can verify whether their model achieves better performance, providing confidence in the proposed solution.

1.**Deepsurv**:DeepSurv implements a deep learning generalization of the Cox proportional hazards model using Theano and Lasagne.DeepSurv has an advantage over traditional Cox regression because it does not require an a priori selection of covariates, but learns them adaptively.However, DeepSurv is good for  only low dimensional data.

2.**DeepHit**: One of the first survival analysis approach based on deep learning to compute survival times is proposed and applied on a breast cancer dataset is called DeepHit.DeepHit makes no assumptions about the underlying stochastic process. 

3.**PMF survival models**: These methods leverage neural networks to maximize the likelihood of right-censored time-to-event data within discrete time. The approach focuses on parameterizing PMF—the probabilities of discrete outcomes—and optimizing the survival likelihood. By probabilistically representing the distribution of event occurrence times, the PMF model provides a detailed understanding of survival analysis. Moreover, its integration with neural networks enables it to handle complex patterns in the data, thereby contributing to robust and reliable survival predictions.
PMF models are designed for discrete events, and they may not be well-suited for situations where events can occur continuously. Continuous-time survival models, such as the Cox Proportional-Hazards model, are more appropriate for handling continuous events.




![image](https://github.com/stutimishra7/Survival-Analysis/assets/105044948/82c06407-4951-4954-9c47-a20c8af44844)


In comparing survival analysis methods, the Cox proportional hazards model with the Random with restart Network (Cox-RWRNet) emerges as the superior model based on the concordance index (c-index). The c-index, a widely utilized metric for evaluating the predictive accuracy of survival models, indicates the proportion of correctly ordered pairs of survival times. In this comparative study, the Cox-RWRNet consistently outperforms other models, including Deepsurv, DeepHit, and PMF, in terms of c-index values. This signifies that the Cox-RWRNet demonstrates enhanced discriminative power and accuracy in predicting survival outcomes. The superior performance of Cox-RWRNet highlights its potential as an effective tool for survival analysis, particularly when compared to alternative methods in the context of the specific dataset or application under consideration.
