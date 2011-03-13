##Example usage##
Examples how to use PEER are provided for each respective interface, including Python and R can be found int he folder examples. 


##PEER command line interface##



##PEER API interface##

#Class VBFA#

* VBFA()

Constructor 

#Setters#
* setPhenoMean(matrix[Samples x genes])

Set the mean expression levels.
Normally, it should be sufficient to use set the log expression levels here. 
Matrix is of size .

* setPhenoVar(matrix[Samples x genes])

Set the expression variance.
Probabilistic normalization approaches may allow to set variances for every probe.
If available, these can bet set here.

* setCovariates(matrix[Samples x covariates])

Set observed covariates 

* setNk(nk)

Set the number of factors to learn

* setNmax_iterations(Nmax_iteartions)

Maximum number of iterations. 
It is advisable to use a high value high such that automated convergence checking is used.

* setTolerenace(double tolerance)

Tolerance level for convergence checking on the lower bound.

* setPriorAlpha(pa,pb)

Prior parameters of the ARD parameter, pa/pb a & b of the Gamma prior.
<ard>  = b/a

* setPriorEps(pa,pb)

Prior parameters of the noise parameter, pa/pc a & b of the Gamma prior.
<eps> = b/a

#Getters#
* matrix[Samples x genes] = getPhenoMean()

* matrix[Samples x genes] = getPhenoVar()

* matrix[Samples x covariates] = getCovariates()

* matrix[Samples x factors] = getX()

Get the learnt latent factors

* matrix[factors x genes]  = getW()

Get the learnt weights of the model

* matrix [factors x 1] = getAlpha()

Get the learnt relevance parameters of the factors

* matrix [samples x genes] = getResiduals()

Get the corrected gene expression levels, 
Yc = Y- W*X
