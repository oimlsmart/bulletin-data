---
pubid: OIML Bulletin 2020-02-03
issue: 2020/02
seq: 3
title: An Input-Output approach to evaluate economic distortion in trade metrology
authors:
- Bruno Amado Rodrigues Filho
- Marcos Trevisan Vasconcellos
- Rodrigo Franco Gonçalves
lang: en
section: technique
kind: article
era: digital-pdf
figures: []
source_pdf: oiml_bulletin_april_2020_part1.pdf
series_continuation: false
---

1 Introduction
Trade involving weights and measures is responsible for
a significant part of all countries’ GDP. Deviations
caused by aggregate values of measurements along a
product supply chain may cause significant distortions
to the economy. The monetary unit associated with this
market asymmetry implies financial losses to the
economy. Studies conducted by several nations have
demonstrated the relevance of products whose value is
based on measurements in both local and global
markets [1–3].
Legal metrology is responsible for applying
regulations to measuring instruments that impact both
the economy and society [4], establishing requirements
such as maximum permissible errors (MPE) in order to
provide the necessary accuracy for fair exchange,
maintaining trade-related measurement errors within
acceptable levels, and thus assuring confidence in the
market [5].
In the 19th century, Charles Babbage [6] realized
that the transaction costs also include a cost element
integrated in the final price of verifying the “goodness”
of what the consumer is purchasing. In trade metrology
these costs involve the legal metrology activities conducted by the State, such as verifications and surveillance. Products and services related to weights and
measures are vital to any economy, for example, the
production and distribution of electricity, whose
infrastructure corresponds to one of the three highest
impacting infrastructures in the UK GDP [7].
Moreover, society and other institutions demand that
rational use is made of national resources to justify the
budget applied in legal metrology, and so it is vital to be
able to quantitatively evaluate the benefit component of
legal metrological control [8]. Additionally, the impact of
metrology and measurement technologies are not well
known, so the budget allocated to research in the field is
under constant pressure [9]. The economic distortion
due to measurement deviations can impact the economy
in both international trade, where deviations in
standards between the exporter and the importer can
cause asymmetry, and also the domestic market, where
the deviation cause a distortion between the buyer and
the seller, leading to financial losses.
Such distortion in the economy has been exhaustively studied by laureate economists such as Arrow,
Akerlof, Spence, Rothschild and Stiglitz [10–14]. In legal
metrology the study of economic distortion caused by
inaccuracy of measuring instruments in the market has
been investigated by studies conducted by Stiefel [8],
Birch [15] and Usuda and Henson [16]; nevertheless, a
consolidated model to evaluate the impact of legal
metrology in the economy is an open issue [17]. A series
of models are under constant development with the aim
of having more accurate models to evaluate the impact
on the economy.
The Input-Output Model (“I-O Model”), developed by
Wassily Leontief allows the interconnections among the
various sectors of economy to be identified due to the
relation between the output of a sector and the input to
other sectors of the economy [18]. The idea of the model
is to consider that deviation in an input also affects the
interdependent areas on that input, generating a chain
reaction throughout the sectors which influences the
whole economy, since the sectors are all interconnected.
For example, a deviation in the fuel sector affects not
only the final users, but also all transportation services
based on fuel. This model has been widely used in a
range of studies such as oil production, water
consumption, energy, and CO2 emissions [19–22]. One of
the main aspects of the model is that it is possible to see
how the change in one demand affects the entire
economy.
While most of the literature that aims to estimate the
impact of metrology on the economy presents
theoretical studies, surveys and test cases using
secondary indicators such as the number of patents,
expenditure and costs for certification, as already
reviewed in the paper entitled “Measuring the benefit of
legal metrology to place it in the National Quality Infrastructure” [23], there are no consolidated models that
can be applied to every economy in order to identify the
losses due to measurement deviations in the market,
allowing comparisons among countries.
ECONOMIC DISTORTION
An Input-Output approach
to evaluate economic
distortion in trade
metrology
BRUNO AMADO RODRIGUES FILHO1
MARCOS TREVISAN VASCONCELLOS1
RODRIGO FRANCO GONÇALVES2,
1 National Institute of Metrology,
Quality and Technology, Legal Metrology
Directory, Rio de Janeiro, Brazil
2 Production Engineering Department,
Polytechnic School,
University of São Paulo, Brazil
18

19
the product output is represented by the final demand
of products F plus the intermediate consumption of
industries U, as seen in (1) [27]. V is the productions
matrix, representing the production for each sector. The
aggregated products in the sectors are represented by g,
as shown in (2):
q = U + F (1)
g = V (2)
The basic definitions of the model are given in (3)
and (4):
U = B ⋅ g (3)
V = D ⋅ q (4)
where represents the product by industry use coefficient
matrix and the industry by product use coefficient
matrix. Using (1), (2), (3) and (4), the product output
and the industry output are given by (5) and (6),
respectively:
q = B ⋅ g + F (5)
g = D ⋅ q (6)
Combining (5) and (6), the I-O Model is represented
by (7), where I represents the identity matrix:
q = [I − B ⋅ D]-1 ⋅ F (7)
Equation 7 represents the fact that the industry
output is dependent on the final demand for products.
The inverse Leontief matrix [I − B ⋅ D]-1 represents
the interdependence between final demand and the
industry output matrices. The matrix [B ⋅ D] represents
the product by the product coefficient matrix. The sum
of the industry output p is represented in (8):
(8)
2.2 An approach to measuring economic distortion
The I-O analysis shows production related to the
economy, considering the intermediate consumption by
the productive sectors and the final demand. The
proposed model considers that consumers are not only
represented by the final demand, but also by industry,
responsible for producing goods to the final demand as
well as inputs to other productive processes.
Then, trade is also represented when an industry
purchases inputs to its process, and during this commercial transaction distortions are also involved. This
aspect represents the goal of the Leontief analysis and it
is incorporated into our model when a measurement
distortion d is applied to the matrices that represent
either the intermediate consumption of industries U and
The objective of the present study is to introduce a
formulation based on the I-O Model to compute the
economic distortion due to measurement errors of
instruments used in the market, considering how an
individual distortion in one economic sector or product
propagates throughout the various productive sectors
and thus affects the entire economy. Thus, the goal is to
use a very consolidated economic model, providing a
robust database, contributing to the state of art once it
incorporates the interconnection of the productive
sector to the economy, since a deviation due to a
measurement error in one input will affect an output in
other sectors. The simulation uses the Brazilian I-O
matrix and was conducted in key sectors of the Brazilian
economy (fuel, utilities and commodities), in order to
obtain economic distortion curves based on the
measurement deviation or measurement error.
2 Methodology
2.1 The I-O Model
The present research was based on the I-O Leontief
static analysis, detailed in this section. We propose a
formulation to measure economic distortion, introducing a percentage deviation d, representing a
measurement deviation, using the classical I-O Model.
For simplicity, we used only positive deviations.
Afterwards, the approach was applied to certain key
products representing major economic sectors: commodities, fuel and utilities. For that, we used the 2015
Brazilian I-O Tables, published by the Brazilian Institute
of Geography and Statistics. Finally, simulations were
conducted using the Scilab version 5.5.2 software. It is
also worth noting that results were displayed in USD,
which allowed comparisons among countries. The
exchange rate is 1.000 USD = 3.3315 BRL, representing
the average exchange rate in 2015 [24].
The I-O Model was developed by the Russian economist Leontief, professor at Harvard, during the 1960’s.
Leontief was awarded the 1973 Nobel Prize for
Economics for his development of the I-O Model. The
model was based on the general equilibrium theory by
Léon Walras [25] and on the assumption that
production processes are connected, and the findings
occur whenever the output of one process becomes the
input to another [18]. This interdependence is
represented in a matrix equation system, where the
outputs of processes are represented by the lines, and
the inputs are represented by the columns. The goal of
the I-O analysis is to describe economic reality as closely
as possible [26]. The more basic form of the I-O Model,
using the industry technology assumption, states that

20
important product in one economy may not be relevant
to another. Since the formulation is based on the I-O
Model, the economic distortion can be simulated only
for those products that are represented as an element in
the matrix and may be difficult to compare for different
countries in some specific areas. Another aspect is the
fact that the model only computes the economic impact
in monetary units, therefore intangible characteristics
provided by legal metrology control such as security,
health and environmental aspects are not considered in
this formulation.
2.4 Case study
The analysis of the economics of trade metrology was
conducted using the latest I-O report data published by
the Brazilian Institute of Geography and Statistics,
representing the economy in 2010 [28]. Resources
consumed by the production processes U, the demand F,
the production by product q and the technical
coefficient matrix D were used as an approach to the
model.
Different key products were selected in order to
understand how a measurement deviation in a product
would affect the whole economy. The products were
selected in line with their impact on the Brazilian
economy, as shown in Table 1. The deviations were set
from 0.5 % to 10 % in order to obtain the economic
distortion curve for each product.
Table 1 Products simulated to compute the economic distortion
In order to identify the impact curve for each
product individually, the matrices d ⋅ F and d ⋅ U were
obtained for the k − th product according to (10) and
(11). For the Brazilian I-O matrix, m = 127 and n = 67.
The Scilab version 5.5.2 software was used to simulate
the economic distortion of the products shown in
Table 1. The code is shown in Figure 1.
The algorithm developed considers the given
matrixes D, q, Un and Fn. For systems where D is not
given, it can also be easily computed according to (4).
It is also worth noting that the coefficient matrix B is
dependent on the distortion d, differently to D.
the final demand of products F. Both matrices are given
in monetary units and represent the amount of money
spent by the productive sectors and the final consumer.
Here, the deviation d is applied to whichever product
represents the average error of the measuring instruments used in the sector, aggregating not only
systematic errors, but also external factors that may
affect a measurement such as weather conditions,
operator expertise and others. The deviation applied to
U and F is represented in (9):
q’ = d ⋅ U + d ⋅ F (9)
Consequently, the I-O Model with the d matrix is
represented by (10), where g’ represents the industry
output considering the deviation. The elements of the
matrices d ⋅ U and d ⋅ F can be represented by (10),
applying a deviation d to the k − th element:
(10)
(11)
Consequently, the I-O Model with the d matrix is
represented by (12), where g’ represents the industry
output considering the distortion of the deviations:
q’ = [I − B’ ⋅ D]-1 ⋅ F’ (12)
The sum of industrial output considering the
distortion d, p’ is representing by (13):
(13)
Finally, the economy distortion due to measurement
errors in the proposed model is given by the difference
between the sum of the production vectors p and p’, as
shown in (14):
(14)
2.3 Limitation of the model
Products and sectors are inserted into the I-O table
according to their relevance to the local economy, so an

21
other sensitive area that can spread extra costs to the
production sector processes. Related to grain
production, errors in soybean measurement represent
higher costs to industry than for coffee, for example,
mainly due to the use of soybean in a longer production
chain than coffee.
4 Conclusion
The proposed model using distortion applied to the
Leontief I-O Model allowed the economic distortion due
to measurement errors to be determined in products
whose value is based on measurements subject to legal
metrology requirements.
The goal of the proposed model is to compute all the
interconnections in each sector of the economy, thus
allowing the economic distortion in the whole economy
to be evaluated. It also shows that the model is
appropriate to national economies once the intermediate processes besides the final demand are
considered when measuring the economic distortion
due to deviations. Another contribution is the use of the
model to identify those products that demand more
accurate metrological control, resulting in better
formulation of metrology policies and budgets.
The resulting economic distortion shows the
importance of ensuring that an adequate national
3 Results and discussion
A linear feature curve, as seen in Figure 1 (R2), was
obtained for each product, given the economic
distortion as a function of the deviation. Additionally,
Table 2 shows the economic distortion for all the
simulations carried out. Electricity, gas and utilities are
displayed as a single product as well as Water, sewerage
and waste management, representing a single element in
the Brazilian I-O Matrix. The linear dependence is also
given in Table 3.
Electricity, gas and utilities have the greatest impact
amongst all the simulated products, followed by diesel,
biodiesel, gasoline, soybean, ethanol and other biofuels,
water, sewerage and waste management, corn, and finally
coffee.
Identifying economically relevant products is an
important aspect of the proposed model, allowing the
national governments to strategically allocate resources
to those products that have more influence on the local
economy, enhancing legal metrology control and
consequently national competitiveness as well as fair
competition at the national level, reducing losses due to
measurement errors.
As can be seen from Figure 2, costs for electricity, gas
and utilities suffer a high impact from measurement
errors, that can spread along the whole production
chain linked to them. Diesel and biodiesel represent
Figure 1 Scilab code simulating the economic distortion

22
Table 2 Economic distortion for each simulated values and product
Table 3 Linear approaches for each product

23
Figure 2 Linear curve representing the ED as a function of the deviations for each product
[2] Sanders R. Why do we regulate measuring instruments
used for trade. OIML Bulletin 2011; LII: 13–15.
[3] Swann P. The economics of metrology and measurement.
United Kingdom: National Measurement Office.
[4] OIML. International Vocabulary of Metrology: Basic and
General Concepts and Associated Terms (VIM). BIPM,
Bureau International des Poids et Mesures, 2012.
[5] Birch J. Economic and social benefits of legal metrology.
OIML Bulletin 2004; XLV: 10–13.
[6] Babbage C. On the Economy of Machinery and
Manufactures. London: Charles Knight Pall Mall East,
1832.
[7] Kelly S, Tyler P, Crawford-Brown D. Exploring
Vulnerability and Interdependency of UK Infrastructure
Using Key-Linkages Analysis. Netw Spat Econ 2016; 16:
865–892.
[8] Stiefel SW. Management assistance for weights and
measures progress, measuring inaccuracy’s economic
distortion. In: Report of the ... National Conference on
Weights and Measures. The Bureau, 1973.
[9] Bowns S, Bradley I, Knee P, et al. Measuring the
economic benefits from R&D: improvements in the MMI
model of the United Kingdom National Measurement
System. Res Policy 2003; 32: 991–1002.
[10] Arrow K. The Limits of Organization. New York: W. W.
Nortorn, 1974.
[11] Akerlof GA. The Market for ‘Lemons’: Quality
Uncertainty and the Market Mechanism. Q J Econ 1970;
84: 488–500.
system is in place to control and monitor the
measurement deviations in view of the impact on the
economy of a single product. A linear dependence was
also observed between the economic distortion and the
measurement error, where the I-O simulations allow the
angular inclination of the curve to be obtained,
permitting the determination of which distortion on
measurements of products have more impact on the
economy. The model may also support national
regulations in order to set maximum permissible errors
according to economic distortion, or even distinct MPEs
for different segments of the production sector and the
final demand, in order to minimize losses to the
economy.
The main disadvantage of the model remains the fact
that not all products are represented in the I-O matrices,
for example in the utility sector product simulated,
where electricity, water, gas and sewerage are computed
as a single product for the Brazilian case.
References
[1] Birch J. Benefit of legal metrology for the economy and
society - A study for the International Committee of Legal
Metrology. Paris, France: International Organization of
Legal Metrology - OIML.

[24] Institute of Applied Economic Research - IPEA,
http://www.ipeadata.gov.br/ExibeSerie.aspx?serid=31924
&module=M&chart=ChartsImage40417902344583176
(accessed 3 June 2020).
[25] Guilhoto J. Input-Output Analysis: Theory and
Foundations (Análise de Insumo-Produto: Teoria e
Fundamentos). SSRN Scholarly Paper ID 1900073,
Rochester, NY: Social Science Research Network,
https://papers.ssrn.com/abstract=1900073 (1 August
2011, accessed 5 May 2017).
[26] Davar E. LeontiefF and Walras: Input-Output and
Reality. Macerata, Italy, p. 12 p.
[27] Handbook of Input-output Table Compilation and
Analysis. UN, 1999.
[28] IBGE. IBGE | Biblioteca | Detalhes | Matriz de insumoproduto : Brasil : 2010. Rio de Janeiro: IBGE,
h t t p : / / b i b l i o t e c a . i b g e . g o v. b r / b i b l i o t e c a -
catalogo?view=detalhes&id=298180 (2016, accessed 5
May 2017).
Author contact details:
Bruno Amado Rodrigues Filho (+55) 11 3581-2322
National Institute of Metrology,
Quality and Technology
Legal Metrology Directorate
Nossa Senhora das Graças Av.
50 Xerém - Duque de Caxias
RJ 25250-020
Brazil
bafilho@inmetro.gov.br
[12] Spence M. Job Market Signaling. Q J Econ 1973; 87:
355–374.
[13] Rothschild M, Stiglitz J. Equilibrium in Competitive
Insurance Markets: An Essay on the Economics of
Imperfect Information. Q J Econ 1976; 90: 629–649.
[14] Stiglitz JE. Globalization and Its Discontents. W. W.
Norton, 2003.
[15] Birch J. Benefit of Legal Metrology for the Economy and
Society. Expert Report, Paris, France: OIML, 2003.
[16] Usuda T, Henson A. Economic Impact of Equivalence of
Measure Standards. NCSL Int Meas 2012; 7: 62–70.
[17] Rodrigues Filho BA, Gonçalves RF. Legal metrology, the
economy and society: A systematic literature review.
Measurement 2015; 69: 155–163.
[18] Leontief W. Structure of the world economy: Outline of a
simple input-output formulation. Proc IEEE 1975; 63:
345–351.
[19] Kerschner C, Hubacek K. Assessing the suitability of
input–output analysis for enhancing our understanding
of potential economic effects of Peak Oil. Energy 2009;
34: 284–290.
[20] Arbex M, Perobelli FS. Solow meets Leontief: Economic
growth and energy consumption. Energy Econ 2010; 32:
43–53.
[21] Velázquez E. An input–output model of water
consumption: Analysing intersectoral water
relationships in Andalusia. Ecol Econ 2006; 56: 226–240.
[22] Su B, Huang HC, Ang BW, et al. Input–output analysis of
CO2 emissions embodied in trade: The effects of sector
aggregation. Energy Econ 2010; 32: 166–175.
[23] Rodrigues Filho. Measuring the benefits of legal
metrology to place it in the National Quality
Infrastructure. OIML Bulletin 2017; LVIII: 19–21.
24
