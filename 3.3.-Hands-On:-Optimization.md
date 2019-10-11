# Optimization-for-ML

This repository aims at collecting and provide as much as possible information about optimization methods, both applicable to machine learning for building prescriptive models based on predictive ones (combinatorial and curve minimization) and other scenarios such as automation and control.

## Derivative-free methods

Related with derivative-free methods, a few examples are shown for a handfull of local and global optimization methods. As for the application scenario, a energy efficiency problem is presented with the main goal of finding the best solution that maximizes quality (minimizes defects), and from that minimizes the energy spent in prodution.

## Case Study Description

In order to develop a solution for the energy efficiency problem in the manufacturing context, different possibilities should be available with the same high production quality, while energy consumption drops. This is applicable in scenarios where the same production quality can be achieved with different parameters in a machine.

Hence, we will start this example by presenting what is called the "process model". In other words, it is a model that predicts the final quality of a certain product regarding the parameters used in the process. For example, imagine a laser welding scenario where a laser beam is placed in a robotic arm with the main goal of welding two metal sheets, one on top of another. Based on this, you might imagine that the quality of the welding is greatly influenced by 1) the velocity of the robotic arm and 2) the power used in the beam. If a high velocity is used, the less profound and shorter the molten area will be, and vice versa. In the same sense, if a high beam power is used, the more profound the welding will be. This way, we can assume that the inputs of the process model are velocity and power, and the output / prediction of the model is the final quality.

In that sense, the ideal case would be to test all the possible parameters in this machine, and map all these parameters into a final quality. Unfortunately, in most cases, the amount of combinations is very high and impossible to test in real conditions (resources and time are not infinite and usualy are scarse). This is where process models come in. Since one of the key advantages of nowadays machine learning algorithms is generalization, the central idea is to perform a certain amount of tests (ideally as much as possible in a realistic manner), register them, and use a e.g. artifical neural network to model this parameter-quality relation. This way, a predictor is trained with the intent to generalize with a high degree of fidelity the final quality of a product given the machine parameters.

Although this topic of machine learning / artificial neural networks / modelling is very interesting, it is out of the scope of this scenario. However, a process model is provided according to the described scenario. The following images display a 3D surface of a machine with velocity and power as inputs and quality as outputs:


<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/quality1.PNG" width="600" />

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/quality2.PNG" width="600" />


## Process Parameter Optimization

The output of the model, namely the final quality of the product, can be seen as the deviation from customer specs. In that sense, the best quality we can have is the value of 0, meaning that we have zero deviation. As you might have realized by now, the prediction from the process model can be used not only to understand the impact certain parameters will have on the final product, but also to look for the best parameters if your quality target is known. In other words, you can try out as many parameters as you want, and make a list of the ones that are near your quality target. In the present context, the ideal case is to have 0 deviation from the desired quality, so the parameters that we are looking for are the ones that produce an output of 0 or near 0.

Hence, if we create a meshgrid / combinations of multiple parameter values, we can plot a surface that describes how parameters relate with the distance from a model prediction and this deviation. The mindset of thinking calculating this distance between model prediction and target is particularly useful for the formulation of optimization algorithms. When we talk about optimization, normally the goal is to find the minimum or maximum point of a curve. This way, calculating a distance is a common minimization problem formulation.

If we assume that <img src="http://latex.codecogs.com/gif.latex?f(\boldsymbol{x})" border="0"/> is the process model, being <img src="http://latex.codecogs.com/gif.latex?\boldsymbol{x} = \{x_1,x_2\}" border="0"/> the velocity and power correspondingly, the objective function that models the distance between model prediction and target deviation is the following:

<img src="http://latex.codecogs.com/gif.latex?h(\boldsymbol{x}) = (f(\boldsymbol{x}) - target)^2" border="0"/>

There are other forms to calculate distances, but for now we'll stick with this one. If we plot the resulting function, we'll get:

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/opt_param1.PNG" width="600" />
<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/opt_param2.PNG" width="600" />

From this graph, you can clearly see that the most desired solutions / parameters that produce best quality are at the bottom. This way, we have a set of possible choices to choose from. Now the question that should be posed is the following: "*If we have a set of solutions that all result in the intended quality, what is the one that minimizes energy consumption?*". If you have realized by now, at the present step you have formulated your first minimization problem...even without learning about optimization algorithms! In this case, looking for the minimium of <img src="http://latex.codecogs.com/gif.latex?h(\boldsymbol{x})" border="0"/> results in the best quality parameters. Now, if from the pool of obtained solutions you want to find the best that minimizes energy consumption, we need to formulate a new optimization problem.

## Energy Efficiency

The first step towards an energy efficiency problem is to know your costs! So, we have defined the following costs for the laser welding problem:

1. Assuming velocity is measured in mm/s, moving faster means consuming more energy. This way, to the velocity we multiply 2€ per hour of use. For example, if the velocity is 5mm/s, the cost will be 10€/h; 10mm/s = 20€/h, 23mm/s = 46€/h;
2. Assuming the power used by the laser beam is kW/h, if we have an average of 66 kW/h we will multiply this value for 20€. For example, if the consumption of laser is 66kW/h we have a cost of 1,320€ or 77kW/h a cost of 1,540€.

Now this allows us to define a new function <img src="http://latex.codecogs.com/gif.latex?g(\boldsymbol{x})" border="0"/> for the energy consumption as follows:

<img src="http://latex.codecogs.com/gif.latex?g(\boldsymbol{x}) = (2x_1) + (20x_2)" border="0"/>

Now we have everything to start looking for the best parameters that minimize both 1) quality deviation and 2) energy consumption. However, there are two different ways to achieve the same goal. In the next two sub-section we will discuss each one in more detail.

### Two-Step optimization

The first approach is called two-step because the two problems of 1) estimate the best parameters for a certain target of quality deviation and 2) energy consumption are tackled independently.

#### Step one

So, in the first problem you can just obtain a set of solutions / parameters that minimize the deviation towards your target. In this case, you have a specific amount of candidate solutions. The amount of candidate solutions is highly dependent on the threshold you define as an acceptable candidate. So, if you set a value of 0.00001 as maximum deviation that you allow for your solution pool, the number of solutions that you will find is very small. This means that you are being very demanding and only accept solution that are near perfect. If you set a value of 0.01, more solutions will enter the pool, meaning that you are a bit more relaxed regarding deviation from target. This threshold is one more parameter that you should be in mind when addressing the process parameter optimization problem.

#### Step two

In the next problem of energy efficiency, the idea is to look, from all your candidate solutions the one that consumes less energy. This is just a regular search in all solutions for the one (<img src="http://latex.codecogs.com/gif.latex?\boldsymbol{x}" border="0"/>) that produces the minimum value of <img src="http://latex.codecogs.com/gif.latex?g(\boldsymbol{x})" border="0"/>.

So, for this case you clearly need to formulate two different problems and have a two-step execution of search alogrithms, first for process parameter optimization and second for the energy efficiency.

What if, instead of formulating two different optimization problems, we could formulate a more complete one to address all-at-once process parameter optimization and energy efficiency? If you're looking for this approach (and made it to this point), next we will teach you how to do it!

### One-Step optimization

So, the common thing between these two optimization problems is that they are both about minimization. Even if one is a maximization problem, please take in mind that it is possible to frame the same problem as minimization. So, if both are minimization problems, we can just combine the two problems in one. However, if you remind your reading from the Two-Step optimization, you need to choose a threshold value to select your candidate solutions. This one-step optimization problem is no different. You should also make a similar decision that will be explained shortly.

So, if we combine the two problems in only one, the result will be:

<img src="http://latex.codecogs.com/gif.latex?g(\boldsymbol{x}) = ((2x_1) + (20x_2))^2 + (f(\boldsymbol{x}) - target)^2" border="0"/>

So far, so good. The squared terms in the objective function are simply to avoid negative numbers and only deal with positive ones (useful for minimization problems). At this stage you might think that with the previous objective function we can solve the energy efficiency problem, but...remember that we told you about a parameter value that you should also find (similar to the threshold). Usually, in optimization problems there's a thing called "preferences". These preferences will determine what you value more in your problem. In the presented expression you have two terms: 1) Process Parameter Optimization and 2) Energy Efficiency. So, which one do you prefer or which one is the most relevant to you in this context?

A small imaginative exercise might help you see this through. In an utopic situation you would produce a certain part without any waste and zero energy consumption. However, since this is not possible, you need to compromise. The question now is in which of the two terms you are willing to compromise the most. If you desregard production quality, the solution that an optimization problem would give you is to produce nothing so you waste nothing! On the other hand, if you desregard energy efficiency you might produce a high quality product but paying much more than you really need.

If you want an optimization algorithm to give a balanced solution, it must know the trade-off between energy efficiency and quality. This is where the "preferences" come in, but with a different naming. The naming for optimization is weight or penalization. In this case, we will be using the term weight because it is more intuitive in the present manufacturing context. So, how to define weights in the objetive function?

The new expression looks like this:

<img src="http://latex.codecogs.com/gif.latex?g(\boldsymbol{x}) = (1-\alpha)(((2x_1) + (20x_2))/100)^2 + \alpha(f(\boldsymbol{x}) - target)^2" border="0"/>

The division by 100 is to level up both terms and put then in the same order of magnitude, acting as normalization. This is not strictly necessary, but in complex cases it might ease the task of the optimization algorithm. Thus, we can see now the effect of the <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> parameter, giving more weight to either energy or quality terms. The following image presents the graph for an <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> of 0.99 (avoid to round numbers such as 1 or 0):

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/cost_energy_099.PNG" width="600" />

Here we can distinguish between good and bad solutions, but our my goal is not just that. From the good solutions, we want to know which one is more efficient. So, if we change the <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> parameter to 0.8, meaning that we compromise on quality to have more efficienct solutions, the following graph is depicted:

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/cost_energy_08.PNG" width="600" />

Here we can see that from the previous good solutions now we can better distinguish them because we increased the importance / weight of energy consumption. Continuing to lower the value of <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> to 0.3 will give even more privilege to energy consumption as depicted:

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/cost_energy_03.PNG" width="600" />

In an extreme case of defining the <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> parameter as 0.0001 (again, avoid rounding numbers) we obtain the following plot:

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/cost_energy_00.PNG" width="600" />

As we can see, we obtain a flat surface and only energy consumption is contemplated. In this case, the "mountains" and "valleys" disapeared and no quality is used when optimizing the solution.

So, after all these plots, the question that should be floating in your head is: "*How the hell can I choose the best <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> parameter? How can optimize it?*". In this case, and contrary to hyper-parameter optimization in ML algorithms, this parameter should NOT be optimized by programmers or data scientists. This should be highly discussed with business people because such a strategic decision will probably have a huge impact in costs and production, and is normally cross company, meaning that it touches in all possible departments (and you don't any piss off everyone with your prescriptive model). The best way to move forward is to make a thorough analysis of possible solutions is by varying the <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> parameter from 0.9999 to 0.0001. The following plot presents exactly the analysis that should be presented to key people in the company.

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/sweet_spot.png" width="600" />

As the intuition told us previously, if you compromise on quality, the energy consuption will decrease and if you compromise on energy a high quality is achieved. Thus, how much to compromise? This is when things get ugly in a company. the quality department will not compromise, as well as the energy department, so you need to show them the numbers (€€) and someone, other than you, will decide. Again, not you! You just lighted up the fire and then someone should jump on it.

This is to say that from this point forward, the decision on how much to compromise depends on the company objectives, available budget, and mindset to risk upon new situations. So, if your company is more conservative or has some financial restrictions, you might choose a high <img src="http://latex.codecogs.com/gif.latex?\alpha" border="0"/> value to focus on quality. If you don't consider the energy optimization scenario your solutions might range from a total costs of 1,256€/h to 1,405€/h in this scenario. Assuming a 24/7 scenario, in a month with 30 days there are a total of 720h. Hence, the costs at the end of the month will range from 904,320€ to 1,012,089€, only with one machine, depending if you already are close to an optimal energy solution or not. Another important aspect that you should manage during the development of a prescriptive system is expectations. As referred, the current solution of the company might already be an efficient good one...but now, you know why! So, before promissing thousands of savings, please take in mind that things might be already efficient. 

The next two tables depict a set of possibilities in terms of quality weight starting from a good initial solution (close to efficient solution in yellow) and a bad initial solution (far from efficient solution in red).

<img src="https://github.com/SYSTEC-FoF-FEUP/Optimization-for-ML/blob/master/savings_best_worst_case.PNG" width="700" />


