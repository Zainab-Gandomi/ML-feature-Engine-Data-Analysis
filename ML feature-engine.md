**ML feature-engine**

<https://www.youtube.com/watch?v=4GpSWgDVCG4>

![](media/image.jpg "Video titled: DA AI Feature Engine"){width="6.072916666666667in"
height="3.5208333333333335in"}

**Feature-engine. In the previous lesson,**\
we looked at a Python module named Pandas. In this lesson, you will
learn a Python\
library called Feature Engine which speeds up the process of feature
engineering.\
As we discussed previously, feature engineering is part of the ML
pipeline\
and is the process of combining business acumen and analytical skills to
extract\
useful information from the existing variables. The goal is features
that are in a more suitable format for an ML model to learn patterns
from. Feature-engine is a Python library for engineering features for
use with machine learning models. This includes missing data imputation,
categorical encoding such as a count or frequency, changing continuous
variables into discrete buckets, transformations such as logarithmic,
removing outliers, creating new features and removing redundant or
duplicate values. It does this through multiple built-in transformers
used to engineer a dataset's variables. The transformers\
learn parameters from the data analogous to model learning and then
transform the data.\
The example shows a dataset where the column Variable1 has missing
data.\
The transformer has calculated the mean value for Variable1, which is 3.
The transformer can then impute the mean value over the missing data. An
ML pipeline is a sequence of tasks that are considered when training a
machine learning model. Distinct transformers are arranged into an ML
pipeline, which helps to streamline the ML pipeline implementation.\
As you have already seen there are multiple out of the box transformers
in feature-engine,\
which are capable of handling a wide range of processes, like imputing
missing data,\
encoding categorical variables, discretizing or transforming numeric
variables, creating\
features, handling outliers and others. In this lesson, you will also
learn how to create your own transformer, so in the event of dealing
with a dataset that needs a specific transformer that you can't find in
feature-engine or in another library, you will have the skills to create
your own transformer and will assemble it in your ML pipeline.\
Why do we need to know feature-engine? It is a centralised library with
a wide range of built-in transformers for engineering your variables. It
reduces the amount of manual feature engineering you will need to do,
therefore saving you time. In addition, the transformers are compatible
with the Scikit-learn transformers so you can run them in sequence as a
pipeline.\
From a technical standpoint the transformers take in a Pandas DataFrame
and return a Pandas DataFrame, which is handy when your project is
either in research or production phase.\
In this lesson, you will learn how to use Feature Engine

Feature-Engine is a Python library that makes feature engineering easier
and faster in machine learning. Feature engineering is the process of
improving existing variables or creating new ones so that a machine
learning model can understand patterns in the data and make better
predictions.

Feature-Engine provides built-in transformers that help us handle
missing values, encode categorical variables, convert continuous
variables into groups (buckets), transform numerical data, handle
outliers, create new features and remove duplicate or unnecessary
variables. For example, if a column has missing values, a transformer
can calculate the mean and use it to replace those missing values.

The main advantage of Feature-Engine is that it saves time by reducing
manual feature engineering. Its transformers work with Pandas DataFrames
and are compatible with Scikit-learn pipelines, allowing us to combine
different transformations into one workflow. We can also create our own
custom transformers when the existing ones do not meet our requirements.
My main understanding is that Feature-Engine helps us prepare
better-quality data for machine learning in a faster, easier and more
organised way.
