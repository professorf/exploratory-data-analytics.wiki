There are several basic concepts and formulas you need to be fluent with in order to be an effective exploratory data analyst:

#Vectors

Vector X is an ordered set of N numbers, where N is defined as its length
x_1…x_N

# Elements or Components

A particular element in the set is denoted by 
x_i

# Sum

The vector sum of the elements is defined as:
S_X=∑_1^N▒x_i 

# Mean

The mean or average of X is defined as:
μ_X=(∑_1^N▒x_i )/N

# Magnitude

The length or magnitude of the vector is define as:
|X|=√(∑_1^N▒x_i^2 )

# Variance
The variance of X is defined as:
〖σ^2〗_X=(∑_1^N▒〖〖(x〗_i-μ_X)〗^2 )/N

# Standard Deviation

The standard deviation of X is defined as:
σ_X=√((∑_1^N▒〖〖(x〗_i-μ_X)〗^2 )/N)

# Covariance

Given a second vector Y, the covariance between those two vectors is:
〖cov〗_XY=(∑_1^N▒〖〖(x〗_i-μ_X)〖(y〗_i-μ_Y)〗)/N

# Correlation

The correlation between those two variables is:
ρ=〖cov〗_XY/(σ_X σ_Y )

# Correlation as Dot-Product

The correlation between X & Y is essentially the dot product of mean centered X and Y:

ρ=(∑_1^N▒〖〖(x〗_i-μ_X)〖(y〗_i-μ_Y)〗)/(√(∑_1^N▒〖〖(x〗_i-μ_X)〗^2 ) √(∑_1^N▒〖〖(y〗_i-μ_Y)〗^2 ))
