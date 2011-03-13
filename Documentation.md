##Example usage##
Examples how to use PEER are provided for each respective interface, including Python and R.

##PEER functions##

#Class VBFA#

* VBFA()

Constructor 

#Setters#
* setPhenoMean(matrix)
Set the mean expression levels.
Normally, it should be sufficient to use set the log expression levels here. 
Matrix is of size [Samples x genes].

* setPhenoVar(matrix)
Set the expression variance.
Probabilistic normalization approaches may allow to set variances for every probe.
If available, these can bet set here.

* setCovariates(matrix)
Set observed covariates [sample x covariates]

#Getters#
* test