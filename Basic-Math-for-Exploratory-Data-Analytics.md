There are several basic concepts and formulas you need to be fluent with in order to be an effective exploratory data analyst. These are:

#Vectors

Vector X is an ordered set of N numbers:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Vector.PNG)

x_1…x_N

# Elements or Components

A particular element in the set is denoted by:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Element.PNG)
 
x_i

# Sum

The vector sum of the elements is defined as:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Sum.PNG)

S_X=∑_1^N▒x_i 

# Mean

The mean or average of X is defined as:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Mean.PNG)

μ_X=(∑_1^N▒x_i )/N

# Magnitude

The length or magnitude of the vector is define as:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Magnitude.PNG)

|X|=√(∑_1^N▒x_i^2 )

# Unit Vector

The unit vector of X or (X normalized) is:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Normalized.PNG)


u_X=X/(|X|)=(x_1/√(∑_1^N▒x_i^2 ),…,x_N/√(∑_1^N▒x_i^2 ))=(x_1/|X| ,…,x_N/|X| )

# Variance

The variance of X is defined as:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Variance.PNG)

〖σ^2〗_X=(∑_1^N▒〖〖(x〗_i-μ_X)〗^2 )/N

# Standard Deviation

The standard deviation of X is defined as:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/StandardDeviation.PNG)

σ_X=√((∑_1^N▒〖〖(x〗_i-μ_X)〗^2 )/N)

# Covariance

Given a second vector Y, the covariance between those two vectors is:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Covariance.PNG)

〖cov〗_XY=(∑_1^N▒〖〖(x〗_i-μ_X)〖(y〗_i-μ_Y)〗)/N

# Correlation

The correlation between those two variables is:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/Correlation.PNG)

ρ=〖cov〗_XY/(σ_X σ_Y )

# Correlation as Dot-Product

The correlation between X & Y is essentially the dot product of mean centered X and Y:

![](https://github.com/professorf/exploratory-data-analytics/blob/master/CorrelationAsDotProduct.PNG)

ρ=(∑_1^N▒〖〖(x〗_i-μ_X)〖(y〗_i-μ_Y)〗)/(√(∑_1^N▒〖〖(x〗_i-μ_X)〗^2 ) √(∑_1^N▒〖〖(y〗_i-μ_Y)〗^2 ))
