<font size=3> This page describes basic linear algebra concepts related
to linear representations in vector spaces. </font>

**Basis Vectors**
-----------------

<font size = 3>

Originally we are given the recorded data in the channel space, say with
<m>n</m> channels, and <m>T</m> samples (i.e. time points, frames). The
data can be thought of as a collection of <m>T</m> vectors in
<m>n</m>-dimensional space, each of which in the case of EEG is a
snapshot of the electric potential at the electrodes (relative to a
given reference) at a particular time point.

The data can also be thought of as a collection of <m>n</m> time series,
or channel vectors, in <m>T</m>-dimensional space; or as a collection of
spatiotemporal data segments (each e.g. an <m>n\\times L</m> matrix) in
<m>(nL)</m>-dimensional space. As we are concerned here with
instantaneous ICA, we'll primarily think of the data as a set of
<m>T</m> vectors in <m>n</m>-dimensional space, disregarding the
temporal order of the vectors.

ICA is a type of linear representation of data in terms of a set of
"basis" vectors. Since we're working here in <m>n</m> channel space, the
vectors we're interested in will be in <m>\\mathbb{R}^n</m>. To
illustrate in the following we'll use a three dimensional example, say
recorded using three channels. The data then is given to us in three
dimensional vector space.


![700px](R3_2.png)


Each of these data points is a vector in three dimensional space.


<m> \\mathbf{x}_1,\\mathbf{x}_2,\\ldots,\\mathbf{x}_T \\in
\\mathbb{R}^3 </m>


In general, any point in <m>n</m>-dimensional space can be represented
as a linear combination of any <m>n</m> vectors that are linearly
independent. For example let's take the vectors,


<m> \[\\mathbf{b}_1 \\mathbf{b}_2 \\cdots \\mathbf{b}_n\] \\triangleq
\\mathbf{B} </m>


Linear independence means that no vector in the set can be formed as a
linear combination of the others, i.e. each vector branches out into a
new dimension, and they do not all lie in a zero volume subspace of
<m>\\mathbb{R}^n</m>. Equivalently, there is no vector
<m>\\mathbf{v}</m> that can mulitply <m>\\mathbf{B}</m> to produce the
zero vector:


<m> \\nexists \\; \\mathbf{v} \\; \\text{such that}\\; \\mathbf{B}
\\mathbf{v} = 0 </m>


Mathematically, this is true if and only if:


<m> \\det \\mathbf{B} \\neq 0 </m>


So for example any data vector, <m>\\mathbf{x} \\in \\mathbb{R}^3</m>,
can be represented in terms of three linearly independent basis vectors,
<m>\\mathbf{b}_1, \\mathbf{b}_2, \\mathbf{b}_3 \\in
\\mathbb{R}^3</m>, using a set of coefficients contained say in some
(unique) coefficient vector, <m>\\mathbf{c} \\in \\mathbb{R}^3</m>:


<m> \\mathbf{x} = \\sum_{i=1}^3 c_i \\mathbf{b}_i =
\\mathbf{B}\\mathbf{c} </m>


A linear representation of the data is a fixed basis set,
<m>\\mathbf{B}</m>, that is used to represent each data point:


<m> \\mathbf{x}_t = \\sum_{i=1}^n c_{it} \\mathbf{b}_i =
\\mathbf{B}\\mathbf{c}_t </m>


If we collect the vectors <m>\\mathbf{X} \\triangleq
\[\\mathbf{x}_1\\cdots \\mathbf{x}_T\]</m> and <m>\\mathbf{C}
\\triangleq \[\\mathbf{c}_1\\cdots \\mathbf{c}_T\]</m>, the we can
write,


<m> \\mathbf{X} = \\mathbf{B}\\mathbf{C} </m>


where <m>\\mathbf{X}</m> is the <m> n \\times T\\;</m> data matrix, <m>
\\mathbf{B}</m> is the <m> n \\times n,\\;</m> matrix of basis vectors,
and <m>\\mathbf{C}</m> is the <m> n \\times T</m> coefficient (or
loading, or weight) matrix, with <m>\\mathbf{c}_t</m> giving the
"coordinates" of the point <m>\\mathbf{x}_t</m> in the coordinate space
represented by the basis <m>\\mathbf{B}</m>.

We have assumed thus far that the data itself is "full rank", i.e. that
there exists a set of <m>n</m> data vectors that are linearly
independent. It may happen, however, that the data do not lie in the
"full volume" of <m>\\mathbb{R}^n</m>, but rather occupy a subspace of
smaller dimension.

In three dimensions, for example, all of the data might exist in a
two-dimensional subspace.


!![400px](R3_3.png)!![400px](R3_4.png)


The data is still represented as points or vectors in three dimensional
space, with three coordinates, but in fact only two coordinates are
required (once a "center" point has been fixed in the subspace).

Even if the data does not lie *exactly* in a subspace, it may be the
case that one of dimensions (directions) is just numerical noise.
Eliminating such extraneous dimensions can lead to more efficient and
stable subsequent processing of the data.

To understand how the data occupies the space volumetrically, and in the
case of data that is not full rank, how to determine which subspace the
data lies in, we will use Principle Component Analysis, described in the
next section.

</font>

**Principle Component Analysis (PCA)**
--------------------------------------

<font size=3> Let the data be represented by an <m> n \\times T</m>
(channels by time points) matrix <m>\\mathbf{X} = \[\\mathbf{x}_1
\\cdots \\mathbf{x}_T\]</m>, which we're thinking of as a set of
<m>T</m> vectors contained in the columns. Let us also assume that the
data is "zero mean", i.e. that the mean of each channel (row of
<m>\\mathbf{X}</m>) has been removed (subtracted from the row), so that:


<m> \\frac{1}{T} \\sum_{t=1}^T \\big\[\\mathbf{X}\\big\]_{it} =\\, 0,
\\quad i = 1,\\ldots, n </m>


Now, one way to determine the rank of the data is to examine the
covariance matrix, or matrix of channel correlations, which is defined
by,


<m> \\mathbf{\\Sigma} \\;\\triangleq\\; \\frac{1}{T} \\sum_{t=1}^{T}
\\mathbf{x}_t \\mathbf{x}_t^T \\;=\\; \\mathbf{X}\\mathbf{X}^T /\\, T
</m>


The matrix <m>\\mathbf{\\Sigma}</m> has the same rank, or intrinsic
dimensionality, as the matrix <m>\\mathbf{X}</m>. If we perform an
eigen-decomposition of <m>\\mathbf{\\Sigma}</m>, we get,


<m> \\mathbf{\\Sigma} \\;=\\; \\sum_{i=1}^{n} \\lambda_i \\mathbf{q}_i
\\mathbf{q_i}^T \\;\\triangleq\\; \\mathbf{Q}\\mathbf{\\Lambda}
\\mathbf{Q}^T </m>


where <m>\\lambda_i</m> and <m>\\mathbf{q}_i,\\, i = 1,\\ldots,n,</m>
are the eigenvalues and eigenvectors respectively.

Since <m>\\mathbf{\\Sigma}</m> is symmetric and "positive semidefinite",
all the eigenvalues are real and non-negative. <m>\\mathbf{\\Sigma}</m>
(and thus <m>\\mathbf{X}</m>) is full rank if and only if all
eigenvalues are strictly positive, i.e. <m> \\lambda_i \> 0, \\quad i =
1,\\ldots, n </m>.

If some of the eigenvalues are zero, then the data is not full rank, and
the rank is equal to the number of nonzero eigenvalues. In this case,
the data lies entirely in the <m>r</m>-dimensional subspace spanned by
the eigenvectors corresponding to the nonzero eigenvalues.


<m> \\mathbf{x}_t = \\sum_{i=1}^r c_{it} \\mathbf{q}_i =
\\mathbf{B}\\mathbf{c}_t </m>


and,


<m> \\mathbf{X} = \\mathbf{B}\\mathbf{C} </m>


where <m>\\mathbf{X}</m> is the <m> n \\times T\\;</m> data matrix, <m>
\\mathbf{B} = \[\\mathbf{q}_1 \\cdots \\mathbf{q}_r\]</m> is the <m> n
\\times r\\;</m> matrix of basis vectors, and <m>\\mathbf{C}</m> is the
<m> r \\times T</m> coefficient matrix, with <m>\\mathbf{c}_t</m>
giving the "coordinates" of the point <m>\\mathbf{x}_t</m> in the
<m>r</m>-dimensional space of the nonzero eigenvectors.

The data <m>\\mathbf{X}</m> is reduced in dimension from <m>n\\times
T</m> to <m>r\\times T</m> by "projecting" onto the <m>r</m>-dimensional
space,


<m> \\mathbf{C} = \\mathbf{B}^T\\mathbf{X} </m>


Analysis may be conducted on the reduced data <m>\\mathbf{C}</m>, e.g.
ICA may be performed, giving results in <m>r</m> dimensional space. The
coordinates in the original <m>n</m> dimensional data space are then
given by simply multiplying the <m>r</m> dimensional vectors by
<m>\\mathbf{B}</m>. The <m>n\\times n</m>, rank <m>r</m>, matrix
<m>\\mathbf{P}</m>,


<m> \\mathbf{P} = \\mathbf{B}\\mathbf{B}^T </m>


in this case is called a "projection matrix", projecting the data in the
full space onto the subspace spanned by the first <m>r</m> eigenvectors.

</font>

**Singular Value Decomposition (SVD)**
--------------------------------------

<font size = 3>

A related decomposition, called the Singular Value Decomposition (SVD),
can be performed directly on the data matrix itself to produce a linear
representation (of possibly reduced rank). The SVD decomposes the data
matrix into,


<m> \\mathbf{X} = \\mathbf{U}\\mathbf{S}\\mathbf{V}^T </m>


where <m>\\mathbf{X}</m> is the <m> n \\times T\\;</m> data matrix, <m>
\\mathbf{U} = \[\\mathbf{u}_1 \\cdots \\mathbf{u}_r\]</m> is the <m> n
\\times r\\;</m> matrix of ortho-normal (orthogonal and unit norm) "left
eigenvectors", <m>\\mathbf{S}</m> is the <m> r \\times r\\;</m> diagonal
matrix of strictly positive "singular values", and <m>\\mathbf{V}</m> is
the <m> T \\times r</m> matrix of orthonormal "right eigenvectors".

From the SVD, we see that,


<m> \\mathbf{\\Sigma} \\;\\triangleq\\; \\mathbf{X}\\mathbf{X}^T /\\, T
\\;=\\; \\mathbf{U}\\mathbf{S}\\mathbf{V}^T
\\mathbf{V}\\mathbf{S}\\mathbf{U}^T /\\, T \\;=\\;
\\mathbf{U}\\mathbf{S}^2\\mathbf{U}^T /\\, T </m>


so that <m>\\mathbf{U} = \\mathbf{Q},</m> and <m>\\mathbf{S}^2 /\\, T =
\\mathbf{\\Lambda}</m>. The SVD directly gives the linear
representation:


<m> \\mathbf{X} \\;=\\; \\mathbf{U}\\mathbf{C}
\\;=\\;\\mathbf{U}\\big(\\mathbf{U}^T\\mathbf{X}\\big) </m>


where <m>\\mathbf{C} = \\mathbf{U}^T\\mathbf{X} =
\\mathbf{S}\\mathbf{V}^T</m>. The vectors in <m>\\mathbf{U}</m> are
orthonormal (orthogonal and unit norm), and the rows of
<m>\\mathbf{C}</m> are orthogonal (since <m>\\mathbf{S}</m> is diagonal,
and <m>\\mathbf{V}</m> is orthonormal.)

The SVD gives the unique linear representation (assuming singular values
are distinct) of the data matrix
<m>\\mathbf{X}=\\mathbf{B}\\mathbf{C}</m> such that the columns of
<m>\\mathbf{B}</m> are orthonormal, and the rows of <m>\\mathbf{C}</m>
are orthogonal (not necessarily unit norm: <m>\\mathbf{C}\\mathbf{C}^T =
\\mathbf{S}^2</m>). (The SVD is actually only unique when the singular
values are all distinct; a subspace determined by equal singular values
does not have a unique orthonormal basis in this subspace, allowing for
arbitrary cancelling rotations of the left and right eigenvectors in
this subspace.)

Having the rows of <m>\\mathbf{C}</m> be orthogonal, i.e. uncorrelated,
is a desirable feature of the representation, but having the basis
vectors be orthonormal is overly restrictive in many cases of interest,
like EEG. However, if we only require the rows of <m>\\mathbf{C}</m> to
be orthogonal, then we lose the uniqueness of the representation, since
for any orthonormal matrix <m>\\mathbf{R}</m>, and any full rank
diagonal matrix <m>\\mathbf{D}</m>, we have,


<m> \\mathbf{X} \\;=\\;
(\\mathbf{U}\\mathbf{S}\\mathbf{R}^T\\mathbf{D}^{-1})(\\mathbf{D}\\mathbf{R}\\mathbf{V}^{T})
</m>


where the rows of the new coefficient matrix
<m>\\mathbf{D}\\mathbf{R}\\mathbf{S}^{-1}\\mathbf{C}</m> are still
orthogonal, but the new matrix of basis vectors in the columns of,
<m>\\mathbf{U}\\mathbf{S}\\mathbf{R}^T\\mathbf{D}^{-1}</m>, are no
longer orthogonal.

A linear representation of the data,


<m> \\mathbf{X} \\;=\\; \\mathbf{B}\\mathbf{C} </m>


implies that the coefficients can be recovered from the data using the
inverse of <m>\\mathbf{B}</m> (or in the case of rank deficient
<m>\\mathbf{B}</m>, any left inverse, like the pseudoinverse):


<m> \\mathbf{C} \\;=\\; \\mathbf{B}^{-1}\\mathbf{X} </m>


</font>

**PCA and Sphering**
--------------------

<font size=3> We have seen that the SVD representation is one linear
representation of the data matrix. The SVD puts,


<m> \\mathbf{R} = \\mathbf{D} = \\mathbf{I} </m>


where <m>\\mathbf{I}</m> is the identity matrix.

Another representation, which we call "sphering", puts,


<m> \\mathbf{R} = \\mathbf{U}, \\quad \\mathbf{D} = \\mathbf{I} </m>


This latter representation has certain advantages. We can show, e.g.,
that the sphering transformation leaves the data changed as little as
possible among all "whitening" transformations, i.e. those that leave
the resulting rows of the coefficient matrix uncorrelated with unit
average power.


<m> \\frac{1}{T} \\sum_{t=1}^T \\big\[\\mathbf{C}\\big\]_{it}^2
\\,=\\, 1, \\quad i = 1,\\ldots, n </m>


This is equivalent to taking <m>\\mathbf{D} = \\mathbf{I}</m>. Let the
general form of a "whitening" decorrelating transformation, then, be:


<m> \\mathbf{B}^{-1} \\;=\\; \\mathbf{R}\\mathbf{S}^{-1}\\mathbf{U}^T
</m>


for arbitrary orthonormal matrix <m>\\mathbf{R}</m>. We measure the
distance of the transformed data from the original data by the sum of
the squared errors:


<m> E (\\mathbf{B}^{-1}) = \\frac{1}{T}\\sum_{t=1}^{T}
{\\\|\\mathbf{x}_t-\\mathbf{B}^{-1}\\mathbf{x}_t\\\|^2} =
\\text{trace}((\\mathbf{I}-\\mathbf{B}^{-1})\\mathbf{\\Sigma}(\\mathbf{I}-\\mathbf{B}^{-1})^T)
=
\\text{trace}(\\mathbf{\\Sigma}+\\mathbf{B}^{-1}\\mathbf{\\Sigma}\\mathbf{B}^{-T})
- 2 \\,\\text{trace}(\\mathbf{B}^{-1}\\mathbf{\\Sigma}) </m>


Writing <m>\\mathbf{B}^{-1}</m> in the general form of the decorrelating
transformation, we get,


<m> E (\\mathbf{R}) = \\text{trace}(\\mathbf{\\Sigma}+\\mathbf{I}) - 2
\\,\\text{trace}(\\mathbf{R}\\mathbf{S}\\mathbf{U}^T) =
\\sum_{i=1}^n\\; \\sigma_{ii}^2 + 1 - 2\\,\\sigma_{ii}
\\mathbf{u}_i^T \\mathbf{r}_i \\ge \\sum_{i=1}^n\\; (\\sigma_{ii} -
1)^2 </m>


Equality is achieved in the last inequality if and only if
<m>\\mathbf{R} = \\mathbf{U}</m>. The resulting minimal squared error is
the same squared error that would be result from simply normalizing the
variance of each channel, which is equivalent to the transformation
<m>\\mathbf{S}^{-1}</m>.

We shall refer to this particular whitening transformation,
<m>\\mathbf{B}^{-1} \\;=\\; \\mathbf{U}\\mathbf{S}^{-1}\\mathbf{U}^T
</m>, as the "sphering" transformation. This matrix is also referred to
as the inverse of the "square root" of the covariance matrix
<m>\\mathbf{\\Sigma}</m>. It is the unique symmetric matrix
<m>\\mathbf{B}^{-1} \\triangleq \\mathbf{W}=\\mathbf{W}^T</m>
satisfying, <m>\\mathbf{\\Sigma} = \\mathbf{W}\\mathbf{W}^T =
\\mathbf{W}^2</m>.

</font>

Remarks:

We can view this result as saying that the whitening matrix
<m>\\mathbf{B}^{-1} \\;=\\; \\mathbf{U}\\mathbf{S}^{-1}\\mathbf{U}^T
</m> changes the data as little as possible, where the data is viewed
either as a collection of channel vectors, or as a collection of channel
time series. The result is not surprising since using <m>\\mathbf{R} =
\\mathbf{U}</m> undoes the initial rotation performed by
<m>\\mathbf{U}^T</m>.

We have found in practice, performing ICA on EEG data, that using the
(symmetric) sphering matrix as an initialization of for ICA generally
yields the best results and the quickest convergence, especially in
comparison with the whitening matrix <m>\\mathbf{B}^{-1} \\;=\\;
\\mathbf{S}^{-1}\\mathbf{U}^T </m>, which might suggest that the former
whitening transformation produces more independent components than the
latter. This is confirmed empirically in our mutual information
computations.

Why should the sphering matrix
<m>\\mathbf{U}\\mathbf{S}^{-1}\\mathbf{U}^T </m> produce more
independent time series and a better starting point for ICA than the
whitening matrix <m>\\mathbf{S}^{-1}\\mathbf{U}^T </m>? In the case of
EEG, this is likely due to the fact that the EEG sensor electrodes are
spread out at distances of the same order as the distance between the
EEG sources. Thus the sources tend to have a much larger effect on a
relatively small number of sensors, rather than a moderate effect on all
of the sensors.

The whitening matrix <m>\\mathbf{S}^{-1}\\mathbf{U}^T </m>, in
projecting the data onto the eigenvectors of the covariance matrix,
produces time series that are each mixtures of all of the channels, and
in this sense more mixed than the original data, in which the sources
distribute over a relatively small number of channels.

The sphering matrix <m>\\mathbf{U}\\mathbf{S}^{-1}\\mathbf{U}^T </m> on
the other hand, rotates the transformed data back into its original
coordinates, and produces time series that are closest to the original
data, which was relatively independent at the start.

By leaving the data in the eigenvector coordinate system, the whitening
matrix <m>\\mathbf{S}^{-1}\\mathbf{U}^T </m> forces the ICA algorithm to
“undo” a great deal of mixing in the time series, and as a starting
point for iterative algorithms, makes it more difficult (in terms of
potential local optima) and more time consuming (since the starting
point is farther from the ICA optimum).

**EEG Data Reference and Re-referencing**
-----------------------------------------

<font size=3> EEG data is recorded as a potential difference between the
electrode location and the reference. Biosemi active recordings use a
reference that is separate from the scalp electrodes. If data is
recorded with a specific electrode reference, then the data essentially
includes a "zero" channel corresponding to the signal at the reference
location relative to itself.

A commonly used reference is the "average reference", which consists
essentially of subtracting the mean scalp potential at each time point
from the recorded channel potential. Let the vector of all ones be
denoted, <m>\\mathbf{e} \\triangleq \[1 \\cdots 1\]^T</m>. If the data
is denoted <m>\\mathbf{X}</m>, then average referenced data is
equivalent to,


<m> (\\mathbf{I} - \\mathbf{e}\\mathbf{e}^T\\! / n) \\mathbf{X}</m>


The average reference reduces the rank of the data because the
referencing matrix is rank <m>n-1</m> (note that if you include the
original reference when computing average reference, average reference
does not reduce the rank of the data). In particular, the vector
<m>\\mathbf{e}</m> is in the "null space" of the referencing matrix:


<m> (\\mathbf{I} - \\mathbf{e}\\mathbf{e}^T\\! / n) \\mathbf{e} =
\\mathbf{0}</m>


The left-hand side is transformed as


<m> (\\mathbf{I} - \\mathbf{e}\\mathbf{e}^T\\! / n) \\mathbf{e}</m>


<m> = \\mathbf{e} - \\mathbf{e}\*(\\mathbf{e}^T\\! \* \\mathbf{e}) /
n</m>


Here, the (1/**n**) is key since
(**e**<sup>*T*</sup>  \* **e**)/**n** = 1. Therefore,


<m> = \\mathbf{e} - \\mathbf{e}</m>


<m> = 0</m>


Re-referencing to a specific channel or channels can be represented
similarly. Let the vector with one in the *j*th position be denoted


<m>\\mathbf{e}_j \\triangleq \[0 \\cdots 0\\,
\\overbrace{1}^{j\\mathrm{th} }\\, 0 \\cdots 0\]^T</m>


Suppose e.g. that the mastoid electrode numbers are <m>j</m> and
<m>k</m>. Then the linked mastoid re-reference is equivalent to:


<m> \\big(\\mathbf{I} -
\\mathbf{e}(\\mathbf{e}_j+\\mathbf{e}_k)^T\\!/2\\big) \\mathbf{X}</m>


Again, however, <m>\\mathbf{e}</m> is in the null space of this
referencing matrix, showing that the rank is <m>n-1</m>. Any referencing
matrix will be rank deficient, and will thus leave the data rank
deficient by one dimension.

In addition to referencing, EEG pre-processing usually includes
high-pass filtering (to reduce non-stationarity caused by slow drifts).
Linear filtering (such as high, low, band-pass, FIR, IIR, etc.) can be
represented as a matrix multiplication of the data on the right by a
large matrix <m>\\mathbf{F}</m> whose columns are time shifted versions
of each other. The combined referencing and filtering operations can be
represented as:


<m> \\big(\\mathbf{I} -
\\mathbf{e}(\\mathbf{e}_j+\\mathbf{e}_k)^T\\!/2\\big) \\mathbf{X}
\\mathbf{F}</m>


The resulting referenced and filtered matrix should remain rank
deficient by one. However when referencing is done first, reducing the
rank by one, and then filtering is performed, it may happen that the
rank of the data increases so that it becomes essentially full rank
again. This is apparently due to numerical effects of multiplying (in
effect) by a <m>T \\times T</m> matrix <m>\\mathbf{F}</m>.

To summarize, re-referencing should reduce the rank of the data,
relegating it to an <m>n-1</m> dimensional subspace of the
<m>n</m>-dimensional channel space. However, subsequent filtering of the
rank-reduced referenced data *may* increase the rank of the data again
(so that the minimum singular value is significantly larger than zero.)
In this case, numerical noise in the vector (direction)
<m>\\mathbf{e}</m> is essentially added back into the data as an
independent component.

</font>