<font size = 3> This page reviews the concepts of random variables
(rv's) and probability density functions (pdfs). It describes
Kullback-Leibler (KL) Divergence and Maximum Likelihood (ML) estimation,
as well as multivariate probability densities and the effect of linear
transformations on multivariate probability density functions. </font>

**RVs and PDFs**
----------------

<font size = 3> A random variable <m>X</m> can be thought of as an
ordinary variable <m>x</m>, together with a rule for assigning to every
set <m>\\mathcal{D}</m> a probability that the variable takes a value in
that set, <m>P(X \\in \\mathcal{D})</m>, which in our case will be
defined in terms of the probability density function:


<m> P(X \\in \\mathcal{D}) = \\int_{\\mathcal{D} } p_{X}(x)\\,dx </m>


That is, the probability that <m>X \\in \\mathcal{D}</m> is given by the
integral of the probability density function over <m>\\mathcal{D}</m>.
So a (continuous) random variable can be thought of as a variable and a
pdf. When the values taken by a random variable are discrete, e.g. 0 or
1, then the distribution associated with the random variable is referred
to as a probability *mass* function, or pmf. Here we will be concerned
primarily with signals taking values in a continuous range.

Continuous random variables are often taken to be Gaussian, in which
case the associated probability density function is the Gaussian, or
Normal, distribution,


<m> p_{X}(x) \\;=\\; \\mathcal{N}(x; \\mu, \\sigma^2) \\;\\triangleq\\;
(2\\pi)^{-1/2}\\sigma^{-1}
\\exp(\\mbox{$-\\frac{1}{2}$}\\hspace{1pt}\\sigma^{-2} (x-\\mu)^2 ) </m>


![500px](Npdf.png)


The Gaussian density is defined by two parameters: the location, or
mean, <m>\\mu</m>, and the scale, or variance, <m>\\sigma^2</m>.

</font>

### Confidence intervals and *p* values

<font size = 3> An example of using the density function to calculate
probabilities is the computation of confidence intervals and <m>p</m>
values. A 95% confidence interval, <m>\\mathcal{D} \\triangleq
\[\\mu-R,\\mu+R\]</m>, is an interval centered around the mean, such
that,


<m> P(\\mu-R\\le X \\le \\mu+R) = \\int_{\\mu-R}^{\\mu+R} p_X(x)\\,dx
\\; = \\; 0.95 </m>


Similarly, a (one-sided) <m>p</m> value or score for an observation
<m>x_0 \> 0</m>, given a probability density function <m>p_0(x)</m> is
given by,


<m> P(X \\ge x_0) = \\int_{x_0}^{\\infty} p_0(x)\\,dx \\; = \\; p </m>


This gives the probability that the random variable takes a value in the
tail region, defined (after the observation) as the set of values with
positive magnitude at least as great as the observed value, given that
the probability density is <m>p_0(x)</m>. (A two-sided <m>p</m> value
concerning the magnitude would include the integral from <m>-x_0</m> to
<m>-\\infty</m> as well.) A low <m>p</m> value can be used as evidence
that the probability density function <m>p_0(x)</m> is not the true
probability density function <m>p_X(x)</m>, i.e. to reject the null
hypothesis that <m>p_0(x)</m> is the probability density function, or
model, associated with <m>X</m>, on the grounds that if it were the
correct model, then an event of very low probability would have
occurred.

Note that the value of a pdf at any point is not a probability value.
Probabilities for continuous random variables are only associated with
*regions*, and are only determined by integrating the pdf.

</font>

### Model Comparison and Posterior Likelihood Evaluation

<font size = 3> Related to the idea of <m>p</m> values is testing the
"goodness of fit" of a model. The model is defined in terms of a
probability distribution, and the fit of the model is defined in terms
of the fit of the model probability distribution to the actual
probability distribution.

Bayes' Rule is often used to calculate the probability that a certain
model, say <m>M_{i}</m> from a set of <m>n</m> models,
<m>M_1,\\ldots,M_n</m>, generated an observation <m>x_0</m>:


<m> P(M_i \| x_0) \\; = \\; \\frac{p(x_0 \| M_i) P(M_i)} {\\sum_{j=1}^n
p(x_0 \| M_j) P(M_j)} </m>


</font>

**Model Fitting -- KL Divergence and ML Estimation**
----------------------------------------------------

<font size = 3> A probability density with a set of parameters can be
thought of as a class or set of probability density functions, for
example the set of all Gaussian densities with <m>-\\infty \< \\mu \<
\\infty, \\; \\sigma^2\>0</m>.

Fitting a model to an observed data set can be thought of as looking for
the particular density in the class of densities defined by the model,
that "best fits" the distribution of the data. One way of defining the
distance between two densities, as a measure of fit, is the
Kullback-Leibler Divergence:


<m> D\\big(p(x) \\\|\\, p_0(x)\\big)\\; \\triangleq \\; \\int p(x) \\log
\\frac{p(x)}{p_0(x)} \\, dx </m>


where <m>p_0(x)</m> is a model density, and <m>p(x)</m> is the true
density. The KL divergence is non-negative and zero if and only if
densities are the same. However note that it is non-symmetric in the
densities. If we write out the KL divergence as stated, we get,


<m> D\\big(p(x) \\\|\\, p_0(x)\\big)\\; \\triangleq \\; \\int -p(x)
\\log p_0(x) \\, dx - h(X) \\; \\ge \\; 0 </m>


where <m>h(X)</m> is the entropy of <m>X</m>. This shows that we the KL
divergence can be viewed as the excess entropy, or minimal coding rate,
imposed by assuming that the distribution of <m>X</m> is <m>p_0</m>.

Writing the KL divergence in this way also shows its relationship to
Maximum Likelihood (ML) estimation with independent samples. In this
case, the ML problem, assuming a model <m>M_0</m> with parameters
<m>\\theta}</m>, for the random variable <m>X</m>, is to maximize:


<m> L(\\{x_1,\\ldots,x_T\\} } \| M_0) \\; = \\; \\sum_{t=1}^T \\log
p_0(x_t) </m>


But by the law of large numbers, we have,


<m> \\frac{1}{T}\\sum_{t=1}^T \\log p_0(x_t) \\to_{T\\to\\infty} \\int
p(x)\\log p_0(x)dx </m>


So in fact,


<m> \\arg \\max_{\\theta} \\frac{1}{T}\\sum_{t=1}^T \\log
p_0(x_t\\,\\, \\\\; \\theta) \\; \\to \\; \\arg \\max_{\\theta}
-D\\big(p(x) \\\|\\, p_0(x \\,\\\\; \\theta)\\big)-h(X) \\; = \\; \\arg
\\min_{\\theta} D\\big(p(x)\\\|\\,p_0(x\\,\\, \\\\; \\theta)\\big) </m>


and we see that as <m>T \\to \\infty</m>, ML estimation is equivalent to
determining the density in the class of densities defined by the
variation of the parameter <m>\\theta</m>.

</font>

**Multivariate Probability Densities and Independence**
-------------------------------------------------------

<font size = 3> As in the univariate case, multivariate RVs are defined
by rules for assigning probabilities to the events that the multivariate
random random variable (i.e. random vector) takes a value in some
multidimensional set.


<m> P\\big(\[X_1,\\ldots,X_n\]^T \\in \\mathcal{D}\\big) =
\\int_{\\mathcal{D} } p_{X_1,\\ldots,X_n}(\\mathbf{x})\\,d\\mathbf{x}
</m>


A set of random variables is defined to be independent if it's joint
probability density function factorizes into the product of the
"marginal" densities:


<m> p_{X_1,\\ldots,X_n}(x_1,\\ldots,x_n) \\; = \\; \\prod_{i=1}^n\\,
p_{X_i}(x_i) </m>


In the case of a random vector with independent components, the
probability that the vector takes a value in a hypercubic set is simply
the product of the probabilities that the individual components lie in
the region defining the respective side of the hypercube:


<m> P\\big(\[X_1,\\ldots,X_n\]^T \\in \\mathcal{D}_1 \\times \\cdots
\\times \\mathcal{D}_n \\big) = \\prod_{i=1}^n\\,P(X_i \\in
\\mathcal{D}_i) </m>


</font>

**Probability Densities of Linear Transformations of RVs**
----------------------------------------------------------

<font size = 3>

If <m>a \\ne 0</m> is a fixed real number, and <m>S</m> is a random
variable <m>X</m> with pdf <m>p_s(s)</m>, then a random variable defined
by


<m> X = a S </m>


has pdf,


<m> p_{x}(x) = \\frac{1}{\|a\|}\\, p_s\\!\\left(\\frac{x}{a}\\right) =
\|a\|^{-1} p_{s}(a^{-1}x) </m>


If <m>A</m> is an invertible <m>n \\times n</m> matrix, and
<m>\\mathbf{s}</m> is a random vector with pdf <m>p_{\\mathbf{s}
}(\\mathbf{s})</m>, then the probability density of the random vector
<m>\\mathbf{x}</m>, produced by the linear transformation,


<m> \\mathbf{x} = \\mathbf{A} \\mathbf{s} </m>


is given by the formula,


<m> p_{\\mathbf{x} }(\\mathbf{x}) = \|\\det \\mathbf{A}\|^{-1}
p_{\\mathbf{s} }(\\mathbf{A}^{-1}\\mathbf{x}) </m>


If <m>\\mathbf{A}</m> is not square, but rather is "undercomplete", <m>n
\\times r</m> with <m>r\<n</m>, then PCA analysis can readily identify
an orthonormal basis for the <m>r</m>-dimensional subspace in which the
data resides, and subsequent processing, e.g. ICA, can generally be
carried out in the reduced <m>r</m>-dimensional space and a square <m>r
\\times r</m> linear transformation.

If there is additional non-negligible noise in the undercomplete or
complete (square) case,


<m> \\mathbf{x} = \\mathbf{A} \\mathbf{s} + \\mathbf{\\nu} </m>


with <m>\\mathbf{\\Sigma} = E\\{\\mathbf{\\nu}\\mathbf{\\nu}^T\\}</m>,
then the problem essentially becomes an "overcomplete" one with
<m>\\tilde{\\mathbf{A} } \\triangleq
\\big\[\\mathbf{A}\\,\\mathbf{\\Sigma}^{1/2}\\big\]</m>.

If the matrix <m>\\mathbf{A}</m> is "overcomplete" with <m>n\>m</m>,
then the pdf of <m>\\mathbf{x}</m> cannot generally be determined in
closed form unless <m>\\mathbf{s}</m> is Gaussian. We will consider the
overcomplete in another section.

</font>