## Contents

***

1. [Introduction](#introduction)
2. [References](#references)
3. [Case Study Overview: The Unsinkable Becomes Unthinkable](#case-study-overview-the-unsinkable-becomes-unthinkable)
4. [Case Study Objectives](#case-study-objectives)
5. [Deconstructing Python](#deconstructing-python)
6. [Variables & Objects](#variables--objects)
7. Conclusion: Putting It All Together

***

## Introduction

***

As a curious 6-year-old, I was nothing short of obsessed with the Titanic disaster. Sure, it was awfully coincidental that this newfound interest aligned with the 1997 movie release, but it was just the latest checked box in a series of inquisitive tastes. 

Despite a rather unconventional palate (my parents regularly explained away my Cher playlist requests to Scoutmasters, Teachers, etc. while desperately trying to conceal beet-red faces from their naive fourth-grade son -- more on that later...), I have always been an academic at heart.

***

## References

***

There were three resources leveraged for this topic:
1. [A Whirlwind Tour of Python](https://nbviewer.jupyter.org/github/jakevdp/WhirlwindTourOfPython/blob/master/Index.ipynb)
2. [The Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)
3. [Python Style Guide & Best Practices](https://www.python.org/dev/peps/pep-0008/)

**Note:** This is not a Case Study for the programming novice. If you are brand new to programming, I recommend you begin with one additional pre-requisite:
1. [Python Principles](https://pythonprinciples.com/)

***

## Case Study Overview: The Unsinkable Becomes Unthinkable

***

![Circa 1912, when icebergs still existed...](https://i.pinimg.com/originals/ec/73/43/ec734331620244dcfdcba11c7c3d019f.jpg)

**_Once upon a time in 1912, when icebergs still existed..._**

Say **_Titanic_** and the word instantly triggers nostalgic recollection. Whether it's the schmaltzy door scene in [the 1997 blockbuster](https://en.wikipedia.org/wiki/Titanic_(1997_film)), sliding down a [mock-up balloon ride](https://www.youtube.com/watch?v=u0TrDGKl4pY) in an era where [September 11th irony is still frowned upon](https://www.washingtonpost.com/news/morning-mix/wp/2016/09/08/the-tacky-practice-of-using-911-to-market-consumer-goods-backfires-yet-again/), or simply a keen interest in proving that the  [iceberg theory no longer prevails](https://www.nytimes.com/2017/01/03/world/europe/titanic-coal-fire-iceberg.html) in the aftermath of #FakeNews, the legend of the tragic Titanic sinking remains one of the most closely followed historical events in the 21st Century.

The Titanic has its spot in the Data Science world, too. In fact, it's the classic intro machine learning problem in the canon of Kaggle competitions _(more info about Kaggle can be found [here](https://github.com/ryrythedataguy/RyanCarrellPortfolio/wiki/Kaggle-Competitions))_. Though the majority of this case study touches upon topics not yet suitable to discuss here, it is a nice intro into the endless applications of data science. 

**Problem Statement**

_One of the reasons that the shipwreck led to such loss of life was that there were not enough lifeboats for the passengers and crew. Although there was some element of luck involved in surviving the sinking, some groups of people were more likely to survive than others, such as women, children, and the upper-class._

_In this challenge, we ask you to complete the analysis of what sorts of people were likely to survive. In particular, we ask you to apply the tools of machine learning to predict which passengers survived the tragedy._


***


## Case Study Objectives

***

I have written an end-to-end Python solution for this Kaggle competition [here](https://github.com/ryrythedataguy/RyanCarrellPortfolio/wiki/Titanic:-Machine-Learning-from-Disaster-(Ryan's-Deep-Dive-Analysis)). However, this case study does **not** cover details pertaining to the actual Kaggle challenge / solution. Instead, it provides an in-depth review of the Python code used to code the solution: **how** it has been coded, **what** the code is doing and **why** this design approach has been taken.

**Details regarding variable selection, solution approach, etc. will be discussed in later sections.**

Expected Outcome:
* Knowledge of Python fundamentals

***

### Deconstructing Python

***

Python is a high-level general-purpose programming language widely used across the Data Science domain.

**Syntax:**

* Comments are indicated with a # sign

* The end of the line does not require punctuation (e.g. ';' in C++)

* Multiple statements can be separated on a single line via a semicolon

* Indentation preceded by a colon indicates a code block, unlike other object-orientated programming languages (e.g. whitespace does not impact C++ code, but brackets indicate code blocks)

* Parentheses are used to group statements (e.g. 7 + 8) and / or to contain the arguments provided to a function call (still required if no argument necessary)

**Example 1:** 

In the following snippet of code, you can see these basic principles highlighted.

```
#Import required libraries for case study
import pandas as pd
import numpy as np

#Load testing & training datasets
train_data = pd.read_csv('.../input/train.csv')
test_data = pd.read_csv('.../input/test.csv')
```

***

### Variables & Objects

***

**Key Highlights:**

* Variables are **pointers** to objects, rather than **containers** of data

* Variable types do not need to be declared; rather, it is sufficient to assign a variable with an equals siqn (e.g. x = 4)

* **Objects** have types, rather than variables. For instance, the object 2.3315 is a **float**, and the object 'hello' is a **string**.

* Every object has **attributes** and **methods**.

  * **Attribute:**

  * **Method:** 

**Binary Operations:**

* Addition

* Subtraction

* Multiplication

* True Division

* Floor Division

* Modulus 

* Exponentiation

* Negation

* Unary Plus