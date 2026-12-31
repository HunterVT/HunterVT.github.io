---
layout: project
type: project
image: img/reu-protein.png
title: "Network Science of Powerlifting"
date: 2026-12-19
published: true
labels:
  - Python
  - Pytorch
  - Machine Learning
  - CVAE
summary: "Construction and exploration of two social powerlifting networks"
---

<style>
blockquote {
  font-size: 0.9em;
}
</style>

### Use of Generative Artificial Intelligence

Generative AI, specifically ChatGPT was used to assist in developing and
debugging the preprocessing notebook/script for the data used in this
project. In addition, Generative AI was also used to prepare citations
for the final report (OpenAI, 2026).

------------------------------------------------------------------------

### Abstract

Powerlifting is a sport where athletes compete doing three lifts, squat,
bench, and deadlift. When it comes to network science, there is work
needed for studying the social connections within the powerlifting
community. Most research that comes out in regards to powerlifting is
much more methods focused, i.e. methods on how lifters can evolve and
get stronger, not how they interact with each other. However, there do
exist studies regarding the network science of other sports. This
project aims to change that for powerlifting and uncover structure
within the powerlifting community and reason about how powerlifters may
interact with each other. This project constructs two bipartite
networks, the first connecting lifters to meets they competed in, and
the other connects lifters to federations they have competed in. The
lifter-meet network is undirected and unweighted, and edges capture a
lifter’s participation in a meet. The lifter-federation network is
undirected and weighted, and edges capture the frequency of how many
times a lifter has competed in a federation. Creating the networks in
this way allows us to explore the participation patterns of powerlifters
across meets and federations, as well as identifying and comparing the
underlying structure and how communities identified differ between
networks. The OpenPowerlifting dataset was used and preprocessed to
include records for sanctioned, raw, full-power meets from 2007 - 2026.
Preprocessing resulted in 428,666 unique lifters and 28,800 meets, and
356 federations. We compute basic graph metrics, examine the degree
distributions, and apply community detection algorithms to examine the
underlying structure of our networks, in hopes of learning participation
patterns, affiliations, and community structure.

------------------------------------------------------------------------

### Introduction

Powerlifting is a strength sport consisting of three barbell lifts:
squat, bench press, and deadlift (International Powerlifting Federation,
2026). Athletes receive three attempts per lift and their heaviest
successful lift contributes to their meet/competition total. Athletes
are allowed to select the weight they lift in competitions. Athletes
compete in meets, and meets are associated with a governing federation.
Lifters are grouped into weight classes, age divisions, sex categories,
and equipment categories. This study is concerned with Raw equipment,
Full-Power competitions, meaning that competitors perform all three
lifts with minimal assistive equipment.

Multiple powerlifting federations exist internationally, and act as a
governing body for competition rules and standards. Some federations
operate independently, while others are affiliated with larger,
international organizations. Athletes may compete in different
federations if they choose.

Powerlifting competitions, or meets are where lifters compete. Lifters
can compete at the local, regional, national, and international, granted
they meet the qualification criteria for a type of meet. Higher-level
competitions bring athletes together from all over the world to compete.

Powerlifters may compete in many meets and federations over the course
of their career. These meets and federations may be associated with
different regions of the world. Participation records provide a means to
represent relationships between athletes, meets, and federations as
networks, allowing for a network science based approach to examine
lifter participation patterns and uncover an underlying structure in the
sport of powerlifting.

------------------------------------------------------------------------

### Motivation / Related Works

The inspiration for this study comes from the application of network
science to other sports. Wäsche et al. (2017) presented a literature
review of social network analysis, and several applications, one of
which included affiliation networks. Buldú et al. (2019) applied network
science to study passing patterns of F.C. Barcelona players, and
analyzed how those patterns may relate to team performance. D’Urso et
al. (2025) applied network science to tennis players and analyzed the
relationships between players and tournaments.

One study of powerlifting and network science was found, performed by
Cappella (2024). Cappella used OpenPowerlifting’s data to analyze
competitive participation of Italian powerlifters, examining both
temporal and static networks, alongside community detection algorithms.

This project aims to look at both meet participation and federation
affiliation, taking inspiration from the mentioned works above. This
study constructs both meet participation and federation affiliation
networks, examines them individually, and compares them. This study
builds upon existing research to explore the broader, global
powerlifting community.

------------------------------------------------------------------------

### Objective

The primary objective of this study is exploratory. We construct two
networks, the lifter-meet and lifter-federaion networks. We compute
basic graph metrics and apply community detection algorithms in order to
uncover participation patterns and the underlying structure of the
broader powerlifting community through a finer meet-focused granularity,
and a coarser federation-focused granularity. The primary questions that
motivate this study are as follows:

1.  Are there any identifiable patterns in regards to the participation
    of powerlifters, and how does participation frequency vary across
    lifters?
2.  To what extent do lifters compete across different federations?
3.  To what extent do lifters competing in the same federation also
    compete in the same meet?
4.  What underlying community structure exists in these two networks?
    How does community structure differ between them?
5.  Do identified communities agree with each other across the two
    networks?

------------------------------------------------------------------------

### Data / Methodology

The data for this project comes from OpenPowerlifting (2026). You can
find more on the data on their website:
<https://openpowerlifting.gitlab.io/opl-csv/> and
<https://openpowerlifting.gitlab.io/opl-csv/bulk-csv-docs.html>. The
data for this project was downloaded on 11-07-2026, and the specific
snapshot of data being used is snapshot `f93a530c`. Their data comes as
a CSV, where each row in the original, downloaded CSV contains a lifter
and a record of their performance at a given meet, along with several
other attributes for both meets, lifters, and federations.

All code for this project can also be found on GitHub, at:
<https://github.com/HunterVT/NetSciPowerlifting>. Instructions on how to
run the code to reproduce this study is in `README.md`.

For more information on preprocessing, please reference the notebook in
`Scripts/Preprocessing.ipynb`, or `Final Report - Preprocessing` within
the `Final Report/` directory as it documents every step taken to
preprocess the data. In that notebook, we construct two networks, the
lifter-meet network, and the lifter-federation network. To summarize the
steps here, we established what we should include and exclude, being
Raw, Full-Power, Sanctioned meets from 2007-2026. We developed unique
identifiers for lifters, meets, and federations. We removed duplicate
participation records. We constructed the lifter-meet network, with
428,666 lifter vertices, 28,800 meet vertices, and 1,108,946 edges,
which is undirected, unweighted, bipartite, and simple. We also
constructed the lifter-federation network, which contains 428,666 lifter
vertices, 356 federation vertices, which is undirected, weighted,
bipartite, and simple, where weight represents the frequency of
competition in a federation.

Constructing the networks in these ways allow us to answer our objective
questions.

------------------------------------------------------------------------

### Analysis and Results

Here, we begin our analysis of the lifter-meet and lifter-federation
networks using R’s igraph package (Csárdi & Nepusz, 2006).

------------------------------------------------------------------------

#### 1. Preparing and Loading the Networks

Running the notebook on the original, downloaded file, produces four csv
files: 1. `final_vertices.csv`: contains lifter and meet vertices 2.
`lifter_meet_edge_list.csv`: contains the edges between lifters and
meets 3. `lifter_federation_vertices.csv`: contains lifter and
federation vertices 4. `lifter_federation_edges_list.csv`: contains
edges between lifters and federation vertices

We first load our datasets, and construct our graph using `igraph`’s
`graph_from_data_frame()` function.

``` r
meet_vertices <- read.csv("Data/final_vertices.csv")
meet_edges <- read.csv("Data/lifter_meet_edge_list.csv")

federation_vertices <- read.csv("Data/lifter_federation_vertices.csv")
federation_edges <- read.csv("Data/lifter_federation_edges_list.csv")
```

We first load the lifter-meet network:

``` r
lifter_meet_network <- graph_from_data_frame(meet_edges, directed=FALSE, vertices=meet_vertices)
summary(lifter_meet_network)
```

    IGRAPH 6e77c7f UN-B 457466 1108946 -- 
    + attr: name (v/c), Name (v/c), Sex (v/c), type (v/c), Federation
    | (v/c), ParentFederation (v/c), Date (v/c), MeetCountry (v/c),
    | MeetState (v/c), MeetTown (v/c), Age (e/n), AgeClass (e/c),
    | BirthYearClass (e/c), Division (e/c), BodyweightKg (e/n),
    | WeightClassKg (e/c), Squat1Kg (e/n), Squat2Kg (e/n), Squat3Kg (e/n),
    | Best3SquatKg (e/n), Bench1Kg (e/n), Bench2Kg (e/n), Bench3Kg (e/n),
    | Best3BenchKg (e/n), Deadlift1Kg (e/n), Deadlift2Kg (e/n), Deadlift3Kg
    | (e/n), Best3DeadliftKg (e/n), TotalKg (e/n), Place (e/c), Dots (e/n),
    | Tested (e/c), Country (e/c), State (e/c)

Then we load the lifter-federation network:

``` r
lifter_fed_network <- graph_from_data_frame(federation_edges, directed=FALSE, vertices=federation_vertices)
summary(lifter_fed_network)
```

    IGRAPH 718d720 UNWB 429022 543827 -- 
    + attr: name (v/c), Name (v/c), Sex (v/c), type (v/c), ParentFederation
    | (v/c), weight (e/n)

Here, we notice that the `type` attribute in both the meet and
federation networks are character attributes, indicated by (v/c), rather
than logical attributes, which is what we want. This is likely due to
Python exporting the values from the preprocessing script as a string
rather than a boolean. See below:

``` r
tibble("Logical Attribute for Meet Network Types" = names(table(V(lifter_meet_network)$type)), Count=as.integer(table(V(lifter_meet_network)$type)))
```

    # A tibble: 2 × 2
      `Logical Attribute for Meet Network Types`  Count
      <chr>                                       <int>
    1 False                                      428666
    2 True                                        28800

``` r
tibble("Logical Attribute for Federation Network Types" = names(table(V(lifter_fed_network)$type)), Count=as.integer(table(V(lifter_fed_network)$type)))
```

    # A tibble: 2 × 2
      `Logical Attribute for Federation Network Types`  Count
      <chr>                                             <int>
    1 False                                            428666
    2 True                                                356

We convert the `type` attribute to a logical boolean so we can correctly
identify the partitions of lifters, meets, and federations for each
network.

``` r
V(lifter_meet_network)$type <- as.logical(V(lifter_meet_network)$type)
V(lifter_fed_network)$type <- as.logical(V(lifter_fed_network)$type)
```

We print both summaries again to verify that our conversion worked, and
verify we do not have any N/A values in the `type` attribute.

``` r
summary(lifter_meet_network)
```

    IGRAPH 6e77c7f UN-B 457466 1108946 -- 
    + attr: name (v/c), Name (v/c), Sex (v/c), type (v/l), Federation
    | (v/c), ParentFederation (v/c), Date (v/c), MeetCountry (v/c),
    | MeetState (v/c), MeetTown (v/c), Age (e/n), AgeClass (e/c),
    | BirthYearClass (e/c), Division (e/c), BodyweightKg (e/n),
    | WeightClassKg (e/c), Squat1Kg (e/n), Squat2Kg (e/n), Squat3Kg (e/n),
    | Best3SquatKg (e/n), Bench1Kg (e/n), Bench2Kg (e/n), Bench3Kg (e/n),
    | Best3BenchKg (e/n), Deadlift1Kg (e/n), Deadlift2Kg (e/n), Deadlift3Kg
    | (e/n), Best3DeadliftKg (e/n), TotalKg (e/n), Place (e/c), Dots (e/n),
    | Tested (e/c), Country (e/c), State (e/c)

``` r
paste("Sum of any N/A values for the lifter-meet network type:", sum(is.na(V(lifter_meet_network)$type)))
```

    [1] "Sum of any N/A values for the lifter-meet network type: 0"

``` r
summary(lifter_fed_network)
```

    IGRAPH 718d720 UNWB 429022 543827 -- 
    + attr: name (v/c), Name (v/c), Sex (v/c), type (v/l), ParentFederation
    | (v/c), weight (e/n)

``` r
paste("Sum of any N/A values for the lifter-federation network type:", sum(is.na(V(lifter_fed_network)$type)))
```

    [1] "Sum of any N/A values for the lifter-federation network type: 0"

We observe from the above summaries that the conversion worked. We now
move to various metric analyses for our networks.

------------------------------------------------------------------------

#### 2. Investigating the Network

Here we explore various metrics and their interpretations for both of
our networks.

##### a. Degree and degree Distributions

First, we look at the degree and degree distributions for each network.
Degree tells us how many connections we have. For the lifter-federation
network, we also look at strength, which is the sum of edge weights for
a given node. We look at the average degree for lifters, meets, and
federations across both networks. We also examine the lifters, meets,
and federations with the highest degrees. For the lifter-federation
network specifically, we examine the weighted degree as well.

We store the degree for each node as an attribute.

``` r
V(lifter_meet_network)$degree <- degree(lifter_meet_network)
V(lifter_fed_network)$degree <- degree(lifter_fed_network)
```

First, we look at the lifter-meet network. We first look at lifers, and
we calculate degree and related metrics for lifters in this network
below.

``` r
lifter_meet_degrees <- degree(lifter_meet_network, v = V(lifter_meet_network)[type == FALSE])
lifter_meet_summary <- summary(lifter_meet_degrees)
tibble("Lifter-Meet Network Degree Metrics - Lifters" = names(lifter_meet_summary), "Degree" = lifter_meet_summary)
```

    # A tibble: 6 × 2
      `Lifter-Meet Network Degree Metrics - Lifters` Degree    
      <chr>                                          <smmryDfl>
    1 Min.                                            1.000    
    2 1st Qu.                                         1.000    
    3 Median                                          2.000    
    4 Mean                                            2.587    
    5 3rd Qu.                                         3.000    
    6 Max.                                           75.000    

We also display the top 10 highest degree lifters.

``` r
top_10_lifters_meet <- top_n_vertices(lifter_meet_network, degree(lifter_meet_network, v = V(lifter_meet_network)[type == FALSE]))
top_10_lifters_meet
```

    + 10/457466 vertices, named, from 6e77c7f:
     [1] 25653  247975 227931 227833 25035  73237  204980 74342  246765 227851

``` r
tibble (
   "Lifter Name" =top_10_lifters_meet$Name,
   "Lifter Degree" = top_10_lifters_meet$degree
)
```

    # A tibble: 10 × 2
       `Lifter Name`    `Lifter Degree`
       <chr>                      <dbl>
     1 Gary Teeter                   75
     2 Charlie Chester               58
     3 Ivan Otim                     56
     4 Thomas Celestin               55
     5 Monte Lofing                  53
     6 Ryan Stewart #1               53
     7 Kelli Fagan                   52
     8 Elizabeth Craven              51
     9 Jari Saario                   49
    10 Jenny Hunter                  48

**Discussion:**

Degree is the number of edges incident on a given vertex/node. In this
case, the interpretation of degree for a lifter is how many meets a
lifter has attended. We can observe from the above that the mean degree
of lifters for the lifter-meet network is about 2.5, and the median is
2, meaning that lifters, on average, have a competition history that
spans about 2-3 meets. We can see that the maximum One lifter, namely
Gary Teeter, from the above table, has competed in 75 meets, far above
the rest of the lifters in the list.

Looking at meets in the same network:

``` r
meets_meet_degrees <- degree(lifter_meet_network, v = V(lifter_meet_network)[type == TRUE])
meets_meet_summary <- summary(meets_meet_degrees)
tibble("Lifter-Meet Network Degree Metrics - Meets" = names(meets_meet_summary), "Degree" = meets_meet_summary)
```

    # A tibble: 6 × 2
      `Lifter-Meet Network Degree Metrics - Meets` Degree    
      <chr>                                        <smmryDfl>
    1 Min.                                            1.00   
    2 1st Qu.                                        12.00   
    3 Median                                         26.00   
    4 Mean                                           38.51   
    5 3rd Qu.                                        47.00   
    6 Max.                                         1245.00   

Looking at the top 10 highest degree meets:

``` r
top_10_meets_meet <- V(lifter_meet_network)[type == TRUE][head(order(meets_meet_degrees, decreasing = TRUE), 10)]

tibble (
   "Meet Name" =top_10_meets_meet$Name,
   "Meet Date" = top_10_meets_meet$Date,
   "Meet Country" = top_10_meets_meet$MeetCountry,
   "Meet Degree" = top_10_meets_meet$degree
)
```

    # A tibble: 10 × 4
       `Meet Name`                          `Meet Date` `Meet Country` `Meet Degree`
       <chr>                                <chr>       <chr>                  <dbl>
     1 Raw Nationals                        2019-10-16  USA                     1245
     2 Raw Nationals                        2018-10-11  USA                     1066
     3 Raw Nationals                        2016-10-13  USA                     1062
     4 Raw National Championships           2017-10-10  USA                     1062
     5 Raw Nationals                        2015-10-15  USA                      989
     6 World Classic Powerlifting Champion… 2019-06-04  Sweden                   923
     7 Collegiate Nationals                 2026-04-09  USA                      905
     8 Collegiate Nationals                 2024-04-11  USA                      905
     9 National Classic Powerlifting Champ… 2022-04-09  India                    896
    10 Raw Nationals                        2023-09-14  USA                      884

**Discussion:**

We can observe from the above that the mean degree of meets for the
lifter-meet network is 38.51, and the median is 26. This would imply
that a typical meet will usually have around 26 competitors, and the
mean degree is likely skewed by huge, mega-competitions, like those
shown in the table above. The median here is more representative of a
typical meet. The largest meets are national level meets, with most
taking place within the United States.

We plot the degree distribution of the entire network below.

``` r
plot(degree_domain(lifter_meet_network, mode="all"), nonzero_degree_distribution(lifter_meet_network, mode="all"),
    log="xy",
     main="Lifter-Meet Network Degree Distribution Log-Log",
     xlab="Degree K", ylab="Probability of Node Having Degree K")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 1 x value <= 0 omitted from
    logarithmic plot

![](NetSciPowerlifting---Copy_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->
**Discussion:** This is what we would expect given our above metrics.
The distribution is skewed to the right, with many nodes being of low
degree. This is synonymous with our table, most lifters compete in few
meets, which is why low degree nodes have high probability. Lower degree
nodes are also likely comprised of smaller, local meets. Higher-degree
vertices on the right of our plot represent lifters who compete
frequently and larger competitions. In addition, since the maximum
lifter node has a degree of 75, any node with a degree higher than 75 is
a meet.

Now, we examine the lifter-federation network.

``` r
lifter_fed_degrees <- degree(lifter_fed_network, v = V(lifter_fed_network)[type == FALSE])
lifter_fed_summary <- summary(lifter_fed_degrees)
tibble("Lifter-Federation Network Degree Metrics - Lifters" = names(lifter_fed_summary), "Degree" = lifter_fed_summary)
```

    # A tibble: 6 × 2
      `Lifter-Federation Network Degree Metrics - Lifters` Degree    
      <chr>                                                <smmryDfl>
    1 Min.                                                  1.000    
    2 1st Qu.                                               1.000    
    3 Median                                                1.000    
    4 Mean                                                  1.269    
    5 3rd Qu.                                               1.000    
    6 Max.                                                 13.000    

``` r
top_10_lifters_fed <- top_n_vertices(lifter_fed_network, degree(lifter_fed_network, v = V(lifter_fed_network)[type == FALSE]))
top_10_lifters_fed
```

    + 10/429022 vertices, named, from 718d720:
     [1] 78883 21388 25036 26102 73736 74342 89247 5347  43737 48282

``` r
tibble (
   "Lifter Name" =top_10_lifters_fed$Name,
   "Lifter Degree" = top_10_lifters_fed$degree
)
```

    # A tibble: 10 × 2
       `Lifter Name`     `Lifter Degree`
       <chr>                       <dbl>
     1 Alastair MacNicol              13
     2 Les Attewell                   12
     3 Matt Slate                     12
     4 Joshua Smith                   12
     5 Joshua Tukua                   12
     6 Elizabeth Craven               12
     7 Liam Belcher                   12
     8 Bruce Barry                    11
     9 Aleksandr Ivanov               11
    10 Jacob Williams                 11

**Discussion:** We can observe from the above tables many lifters do not
compete across many federations. In fact, according to the degree
metrics table above, the mean and median are both essentially 1, which
is a strong indicator that many lifters stick to one federation. This
could be due to the fact that federations have different rules and
equipment, so changing federations may impact how lifters approach their
training and meet preparation. One example is that one federation may
use a heavier squat bar instead of a standard power bar. A seemingly
small difference like that can end up making a huge difference for an
athlete’s performance when unprepared. However, there are a few lifters
that compete across many federations, as evidenced by the top 10 lifters
above. These lifters have competed in over 10 different federations.
Differences between federations may mean nothing to these lifters, who
may have found an optimal training strategy for themselves that allow
them to be more versatile athletes across different federations. Let’s
now examine the degree metrics of federations.

``` r
feds_fed_degrees <- degree(lifter_fed_network, v = V(lifter_fed_network)[type == TRUE])
feds_fed_summary <- summary(feds_fed_degrees)
tibble("Lifter-Federation Network Degree Metrics - Federations" = names(feds_fed_summary), "Degree" = feds_fed_summary)
```

    # A tibble: 6 × 2
      `Lifter-Federation Network Degree Metrics - Federations` Degree    
      <chr>                                                    <smmryDfl>
    1 Min.                                                         1.0   
    2 1st Qu.                                                     80.5   
    3 Median                                                     244.5   
    4 Mean                                                      1527.6   
    5 3rd Qu.                                                   1046.2   
    6 Max.                                                     63170.0   

``` r
top_10_feds_fed <- V(lifter_fed_network)[type == TRUE][head(order(feds_fed_degrees, decreasing = TRUE), 10)]

tibble (
   "Federation Name" =top_10_feds_fed$Name,
   "Parent Federation" = top_10_feds_fed$ParentFederation,
   "Federation Degree" = top_10_feds_fed$degree
)
```

    # A tibble: 10 × 3
       `Federation Name` `Parent Federation` `Federation Degree`
       <chr>             <chr>                             <dbl>
     1 USPA              "IPL"                             63170
     2 USAPL             ""                                58881
     3 USAPL             "IPF"                             52069
     4 FPR               "IPF"                             17087
     5 CPU               "IPF"                             16820
     6 EPA               "IPF"                             15485
     7 WRPF              "WRPF"                            13460
     8 FFForce           "IPF"                              9974
     9 AMP               "IPF"                              9270
    10 RPS               ""                                 9033

**Discussion:** We can observed from the tables above that many of the
federations are small relative to the top 10, evidenced by the
difference between the median and the mean. The federations of larger
degree are likely skewing the mean. Many of the smaller federations
likely have a competitor population around 244. The federation table
above tells us something interesting. Again, these federations are
likely skewing the mean to the right. USPA has the largest federation
degree, indicating that in our networks, it has the most participation
from unique lifters. USPA (United States Powerlifting Association) and
USAPL (USA Powerlifting) are the largest federations in our network, and
both are United States based federations. It is reasonable to infer here
that powerlifting in the United States is much more popular relative to
other countries. But, that inference does not take into account that
people from other countries may come into the United States to compete.
More work should be done here to investigate how lifters may travel to
competitions.

Something interesting to note here are the two USAPL entries, one with
the IPF (International Powerlifting Federation) parent federation, and
one without. The IPF is seen as the gold-standard international-level
federation in raw powerlifting. Before 2021, the USAPL and IPF were
affiliated federations, where USAPL athletes could compete and
potentially progress their way into an international championship held
by the IPF. In 2021, the IPF voted to remove the USAPL federation as an
affiliate due to misaligned drug-testing standards (International
Powerlifting Federation, 2021a). USAPL has their own stricter testing
standards, compared to the IPF who follow WADA (World Anti-Doping
Association) standards (USA Powerlifting, 2021). Powerlifting America
(shown as AMP in the above table), became the USA’s IPF affiliate soon
after the USAPL was removed (International Powerlifting Federation,
2021b). We can see from the above table that membership in USAPL before
and after the split are comparable, with USAPL having more unique
lifters after the split. It is possible that people may prefer the
USAPL’s stricter doping standards, as evidenced with the higher raw
lifter count. However, these counts do not tell us anything about the
trends in both growth and decline of federations, so more work needs to
be done in that aspect.

Since we are looking at the last 10 years of competition data, we
essentially have five years of data for the USAPL/IPF affiliation, and
five years after their split. This would make an excellent temporal
study, as viewing how the federations change over that period of time
would give insight on how the split affected athlete participation in
those two federations.

We now look at the degree distribution of the lifter-federation network.
We plot the degree distribution below:

``` r
plot(degree_domain(lifter_fed_network, mode="all"), nonzero_degree_distribution(lifter_fed_network, mode="all"),
     log="xy",
     main="Lifter-Fed Network Degree Distribution Log-Log",
     xlab="Degree K", ylab="Probability of Node Having Degree K")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 1 x value <= 0 omitted from
    logarithmic plot

![](NetSciPowerlifting---Copy_files/figure-gfm/unnamed-chunk-18-1.png)<!-- -->
**Discussion:** The lifter-federation network is also heavily skewed to
the right. We see a steep decline from nodes having a degree of 1 to 10.
Nodes with 1 degree are prevalent in our networks, again indicating that
many lifters tend to only compete in one federation. The flat tail in
our plot represents that higher-degree observations occur very rarely
with low probability. An interesting thing to note here is that lifters
may participate in many meets, yet not be affiliated with that many
federations. This would imply that competition frequency does not
correlate much with competing across federations.

We briefly look at the strength of the lifter-federation network as
well.

``` r
V(lifter_fed_network)$strength <- strength(lifter_fed_network)

fed_fed_strength <- V(lifter_fed_network)[type == TRUE]$strength
fed_fed_strength_summary <- summary(fed_fed_strength)

lifter_fed_strength <- V(lifter_fed_network)[type == FALSE]$strength
lifter_fed_strength_summary <- summary(lifter_fed_strength)

tibble(
  Statistic = names(lifter_fed_strength_summary),
  "Lifter Strength" = as.numeric(lifter_fed_strength_summary),
  "Federation Strength" = as.numeric(fed_fed_strength_summary)
)
```

    # A tibble: 6 × 3
      Statistic `Lifter Strength` `Federation Strength`
      <chr>                 <dbl>                 <dbl>
    1 Min.                   1                      1  
    2 1st Qu.                1                     89.8
    3 Median                 2                    325  
    4 Mean                   2.59                3115. 
    5 3rd Qu.                3                   1622  
    6 Max.                  75                 130936  

We display the lifters with the highest strength below:

``` r
top_10_lifters_fed_strength <- V(lifter_fed_network)[type == FALSE][head(order(lifter_fed_strength, decreasing = TRUE), 10)]


tibble (
   "Lifter Name" =top_10_lifters_fed_strength$Name,
   "Lifter Strength" = top_10_lifters_fed_strength$strength
)
```

    # A tibble: 10 × 2
       `Lifter Name`    `Lifter Strength`
       <chr>                        <dbl>
     1 Gary Teeter                     75
     2 Charlie Chester                 58
     3 Ivan Otim                       56
     4 Thomas Celestin                 55
     5 Monte Lofing                    53
     6 Ryan Stewart #1                 53
     7 Kelli Fagan                     52
     8 Elizabeth Craven                51
     9 Jari Saario                     49
    10 Jenny Hunter                    48

We display the federations with the highest strength alongside their
degree below:

``` r
top_10_feds_fed_strength <- V(lifter_fed_network)[type == TRUE][head(order(fed_fed_strength, decreasing = TRUE), 10)]

tibble(
  "Federation Name" = top_10_feds_fed_strength$Name,
  "Parent Federation" = top_10_feds_fed_strength$ParentFederation,
  "Federation Degree" = top_10_feds_fed_strength$degree,
  "Federation Strength" = top_10_feds_fed_strength$strength,
)
```

    # A tibble: 10 × 4
       `Federation Name` `Parent Federation` `Federation Degree`
       <chr>             <chr>                             <dbl>
     1 USAPL             ""                                58881
     2 USPA              "IPL"                             63170
     3 USAPL             "IPF"                             52069
     4 CPU               "IPF"                             16820
     5 FPR               "IPF"                             17087
     6 EPA               "IPF"                             15485
     7 FFForce           "IPF"                              9974
     8 WRPF              "WRPF"                            13460
     9 NSF               "IPF"                              4240
    10 BVDK              "IPF"                              5891
    # ℹ 1 more variable: `Federation Strength` <dbl>

**Discussion:**

The strength of the lifter-federation network gives another perspective
on participation, telling a similar story as the degree. We observe from
the strength metrics table that the median is 325, while the mean is
~3115. This tells us that again, the mean is disproportionately affected
by federations of overwhelming strength. A small number of federations
account for the overall competition activity, evidenced by the
federation strength table above. The USAPL and USPA facilitate an
overwhelming portion of competition activity. The difference here
between strength and degree is that strength measures both the repeated
participation in a federation and how many federations a lifter competes
across.

###### b. Transitivity

We include a brief portion on transitivity. We expect transitivities of
0 for these networks as they are bipartite.

Lifter-meet network:

``` r
transitivity(lifter_meet_network, type="global")
```

    [1] 0

Lifter-federation network:

``` r
transitivity(lifter_fed_network, type="global")
```

    [1] 0

**Discussion:**

Both networks have a transitivity of 0, which was to be expected. Both
networks are bipartite, meaning edges can only exist between the two
partitions of nodes, not within a partition (i.e. no lifter-lifter
edges). For this reason, triangles do not exist in these networks, which
brings the transitivity to 0. Conventional transitivity tells us nothing
about community structure, so we move to other metrics below.

##### c. Assortativity

We now examine assortativity, which examines the correlation between the
degree of nodes connected with an edge (Newman, 2003). An assorativity
of less than 0 would imply that high-degree nodes tend to connect to low
degree nodes, a value of 0 would imply little association, and greater
than 0 would imply that nodes tend to connect to nodes of similar
degree. We expect negative assortativity from our networks, as earlier
when looking at degree, we observed many low degree nodes with few high
degree nodes, where most lifters have low degree, and meets/federations
can have hundreds, thousands, or even more competitors associated with
them. We examine the degree assortativity, as well as the strength
assortativity of both networks below.

``` r
V(lifter_fed_network)$strength <- strength(lifter_fed_network)
tibble(
  Network = c("Lifter-Meet", "Lifter-Federation"),
  "Degree Assortativity" = c(
    assortativity_degree(lifter_meet_network),
    assortativity_degree(lifter_fed_network)
  ),
  "Strength Assortativity" = c(
    "N/A",
    assortativity(lifter_fed_network, V(lifter_fed_network)$strength)
  )
)
```

    # A tibble: 2 × 3
      Network           `Degree Assortativity` `Strength Assortativity`
      <chr>                              <dbl> <chr>                   
    1 Lifter-Meet                       -0.187 N/A                     
    2 Lifter-Federation                 -0.287 -0.287834506706639      

**Discussion:**

As expected, our degree assortativity is negative, indicating many
connections between high degree nodes and low degree nodes, with the
federation network experiencing more disassortativity Degree and
strength assortativity are very similar in the federation network,
indicating that the edge weights, or repeated competition within
federations have marginal effect on assortativity. This may be due to
the bipartite structure and the degree distribution for both networks,
because of the high degree disparity between lifters, meets, and
federations.

##### d. Connected components

We now move to identifying connected components within our networks.
Identifying connected components will tell us about the overall, global
structure of our networks and determine if the networks seem to be
interconnected or fragmented. Both of our networks are undirected, so
weakly and strongly connected components are the same. We compute the
component count for each network below.

``` r
lifter_meet_components <- components(lifter_meet_network)
lifter_fed_components <- components(lifter_fed_network)

tibble(
  "Lifter-Meet Network CC Count" = lifter_meet_components$no,
  "Lifter-Federation Network CC Count" = lifter_fed_components$no,
)
```

    # A tibble: 1 × 2
      `Lifter-Meet Network CC Count` `Lifter-Federation Network CC Count`
                               <dbl>                                <dbl>
    1                            321                                   10

Next, we display the sizes of each component for each network.
Lifter-Meet is shown first:

``` r
tibble(
  "Lifter-Meet Component Sizes" = names(table(lifter_meet_components$csize)),
  "Count" = table(lifter_meet_components$csize)
)
```

    # A tibble: 21 × 2
       `Lifter-Meet Component Sizes` Count      
       <chr>                         <table[1d]>
     1 2                             159        
     2 3                              70        
     3 4                              38        
     4 5                              17        
     5 6                               6        
     6 7                               5        
     7 8                               3        
     8 10                              2        
     9 11                              3        
    10 12                              1        
    # ℹ 11 more rows

Lifter-Federation:

``` r
tibble(
  "Lifter-Federation Component Sizes" = names(table(lifter_fed_components$csize)),
  "Count" = table(lifter_fed_components$csize)
)
```

    # A tibble: 5 × 2
      `Lifter-Federation Component Sizes` Count      
      <chr>                               <table[1d]>
    1 2                                   4          
    2 4                                   2          
    3 5                                   2          
    4 22                                  1          
    5 428974                              1          

One can observe from the above tables that there exists a giant
component in each of the networks. We examine this further below in our
next table:

``` r
tibble(
  Network = c("Lifter-Meet", "Lifter-Federation"),
  "Giant Component Size" = c(
    max(lifter_meet_components$csize),
    max(lifter_fed_components$csize)
  ),
  "Percentage of Vertices" = c(
    max(lifter_meet_components$csize) / vcount(lifter_meet_network) * 100,
    max(lifter_fed_components$csize) / vcount(lifter_fed_network) * 100
  )
)
```

    # A tibble: 2 × 3
      Network           `Giant Component Size` `Percentage of Vertices`
      <chr>                              <dbl>                    <dbl>
    1 Lifter-Meet                       456083                     99.7
    2 Lifter-Federation                 428974                    100.0

**Discussion:**

We observe from the above tables that both the lifter-meet and
lifter-federation networks contain a single, giant component that has
over 99% of their vertices respectively. The lifter-federation network
specifically provides greater connectivity by connecting lifters who
compete in different meets under the same federation. The remaining
connected components are relatively small and make up less than 1% of
the overall network, indicating that the networks do not have much
fragmentation. But, the lifter-meet network does experience more
fragmentation, relative to the lifter-federation network, as evidenced
by the higher count of connected components. Even though lifters do not
participate much across federations, and the participation rate for
powerlifters is about 2-3 meets when looking at our previous degree
analysis, the powerlifting community is interconnected, low
participation in these networks still produce global connectivity.

One such explanation for this interconnection could be the hierarchy of
types of meets. In the United States, namely referencing the USAPL,
there are local meets, regional meets, national meets, and sometimes
international meets, each with their own qualifying totals(USA
Powerlifting, n.d.). To compete in a regional meet, one must achieve a
qualifying total in a local meet. To compete in a national meet, one
must achieve a qualifying total in a regional meet. To compete in an
international, world level meet, one must again, achieve a qualifying
total or win their weight class at nationals. However, these qualifying
totals do vary from year to year, and because we examine the last 20
years, this explanation may not be universally applicable. It is
reasonable to infer that lifters that go on to compete in the higher
level meets, namely, regional, national, and even international, along
with the meets themselves, act as bridges that reach the majority of the
remaining powerlifting community. This provides an interesting
motivation for future work: which athletes, meets, and federations serve
as bridges that connect the broader powerlifting community together?

These findings motivate community detection. Even with our network
exhibiting high global connectivity, we now want to examine how the
broader population may organize itself into smaller communities.

##### e. Community Detection

First, we compute the Louvain (Blondel et al., 2008) and Leiden (Traag
et al., 2019) partitions for our meet network.

Louvain:

``` r
lifter_meet_louvain <- cluster_louvain(lifter_meet_network)
V(lifter_meet_network)$louvain <- as.integer(membership(lifter_meet_louvain))
# Make a table of partition sizes
tibble(
  "Community Size" = names(table(V(lifter_meet_network)$louvain)), 
  Count = table(V(lifter_meet_network)$louvain)
  )
```

    # A tibble: 415 × 2
       `Community Size` Count      
       <chr>            <table[1d]>
     1 1                    2      
     2 2                 6819      
     3 3                 5571      
     4 4                35886      
     5 5                 1848      
     6 6                 2227      
     7 7                15343      
     8 8                27156      
     9 9                 3069      
    10 10                1528      
    # ℹ 405 more rows

Leiden:

``` r
lifter_meet_leiden <- cluster_leiden(lifter_meet_network, objective_function = "modularity")
V(lifter_meet_network)$leiden <- as.integer(membership(lifter_meet_leiden))
tibble(
  "Community" = names(table(V(lifter_meet_network)$leiden)), 
  Count = table(V(lifter_meet_network)$leiden)
  )
```

    # A tibble: 423 × 2
       Community Count      
       <chr>     <table[1d]>
     1 1             2      
     2 2          6780      
     3 3         38013      
     4 4         14895      
     5 5            58      
     6 6         12271      
     7 7         28032      
     8 8          1799      
     9 9            25      
    10 10         6714      
    # ℹ 413 more rows

We display various metrics below for each community detection algorithm:

``` r
tibble(
  Metric = c(
    "Number of Communities",
    "Modularity",
    "Largest Community Size",
    "Median Community Size"
  ),
  Louvain = c(
    length(lifter_meet_louvain),
    modularity(lifter_meet_network, membership(lifter_meet_louvain)),
    max(sizes(lifter_meet_louvain)),
    median(as.numeric(sizes(lifter_meet_louvain)))
  ),
  Leiden = c(
    length(lifter_meet_leiden),
    modularity(lifter_meet_network, membership(lifter_meet_leiden)),
    max(sizes(lifter_meet_leiden)),
    median(as.numeric(sizes(lifter_meet_leiden)))
  )
)
```

    # A tibble: 4 × 3
      Metric                   Louvain    Leiden
      <chr>                      <dbl>     <dbl>
    1 Number of Communities    415       423    
    2 Modularity                 0.818     0.871
    3 Largest Community Size 82806     38013    
    4 Median Community Size      3         3    

**Discussion:**

We observe that Leiden achieved higher modularity, indicating that
Leiden optimized the modularity objective better. In addition, it is
possible that achieved a finer granularity of community detection, as
the largest community detected by Leiden is less than half the size of
the community detected by Louvain. These algorithms organize these
communities differently. Both also have a median of three, likely
influeced by the numerous, small components we looked at earlier.

We now move to look the top 10 largest communities each algorithm
produced.

``` r
top_10_meet_leiden <- head(sort(sizes(lifter_meet_leiden), decreasing = TRUE), 10)
top_10_meet_louvain <- head(sort(sizes(lifter_meet_louvain), decreasing = TRUE), 10)
tibble(
  "Rank" = 1:10,
  "Louvain Community" = names(top_10_meet_louvain),
  "Louvain Size" = as.integer(top_10_meet_louvain),
  "Leiden Community" = names(top_10_meet_leiden),
  "Leiden Size" = as.integer(top_10_meet_leiden)
)
```

    # A tibble: 10 × 5
        Rank `Louvain Community` `Louvain Size` `Leiden Community` `Leiden Size`
       <int> <chr>                        <int> <chr>                      <int>
     1     1 12                           82806 3                          38013
     2     2 19                           39284 49                         34628
     3     3 4                            35886 27                         30992
     4     4 8                            27156 7                          28032
     5     5 13                           22004 47                         21707
     6     6 18                           21865 33                         20891
     7     7 11                           16966 12                         17514
     8     8 7                            15343 14                         16882
     9     9 27                           12183 4                          14895
    10    10 14                           10216 24                         13021

``` r
tibble(
  Algorithm = c("Louvain", "Leiden"),
  "Combined Size of Top 10 Communities" = c(
    sum(top_10_meet_louvain),
    sum(top_10_meet_leiden)
  ),
  "Percentage of Network" = c(
    sum(top_10_meet_louvain),
    sum(top_10_meet_leiden)
  ) / vcount(lifter_meet_network) * 100
)
```

    # A tibble: 2 × 3
      Algorithm `Combined Size of Top 10 Communities` `Percentage of Network`
      <chr>                                     <int>                   <dbl>
    1 Louvain                                  283709                    62.0
    2 Leiden                                   236575                    51.7

We observe from the above table that Louvain concentrates more vertices
into the largest communities. We can also see that Leiden produces a
more evenly sized communities in the top 10. But, overall, community
sizes between algorithms is different. We delve a little deeper and look
at the largest communities both algorithms produced and how many meets
and federations are associated with each community for both algorithms.

First we look at Louvain’s partitions, starting with countries.

``` r
largest_louvain_meets <- V(lifter_meet_network)[
  louvain == as.integer(names(top_10_meet_louvain)[1]) & type == TRUE
]

largest_louvain_countries <- head(
  sort(table(largest_louvain_meets$MeetCountry), decreasing = TRUE), 10
)

largest_louvain_federations <- head(
  sort(table(largest_louvain_meets$Federation), decreasing = TRUE), 10
)

tibble(
  Country = names(largest_louvain_countries),
  "Meet Count" = as.integer(largest_louvain_countries),
  "Percentage" = as.numeric(largest_louvain_countries) /
    length(largest_louvain_meets) * 100
)
```

    # A tibble: 10 × 3
       Country           `Meet Count` Percentage
       <chr>                    <int>      <dbl>
     1 USA                       4669    99.5   
     2 Australia                    3     0.0639
     3 England                      3     0.0639
     4 Ireland                      3     0.0639
     5 Cayman Islands               2     0.0426
     6 US Virgin Islands            2     0.0426
     7 Brazil                       1     0.0213
     8 Canada                       1     0.0213
     9 Costa Rica                   1     0.0213
    10 Germany                      1     0.0213

Federations:

``` r
tibble(
  Federation = names(largest_louvain_federations),
  "Meet Count" = as.integer(largest_louvain_federations),
  "Percentage" = as.numeric(largest_louvain_federations) /
    length(largest_louvain_meets) * 100
)
```

    # A tibble: 10 × 3
       Federation `Meet Count` Percentage
       <chr>             <int>      <dbl>
     1 USAPL              2405     51.3  
     2 USPA               1477     31.5  
     3 WRPF                207      4.41 
     4 AMP                 187      3.99 
     5 PLU                  83      1.77 
     6 SPF                  54      1.15 
     7 IPL                  42      0.895
     8 RPS                  35      0.746
     9 APF                  33      0.703
    10 NPL                  22      0.469

Next, we look at Leiden’s, starting with country.

``` r
largest_leiden_meets <- V(lifter_meet_network)[
  leiden == as.integer(names(top_10_meet_leiden)[1]) & type == TRUE
]

largest_leiden_countries <- head(
  sort(table(largest_leiden_meets$MeetCountry), decreasing = TRUE), 10
)

largest_leiden_federations <- head(
  sort(table(largest_leiden_meets$Federation), decreasing = TRUE), 10
)

tibble(
  Country = names(largest_leiden_countries),
  "Meet Count" = as.integer(largest_leiden_countries),
  "Percentage" = as.numeric(largest_leiden_countries) /
    length(largest_leiden_meets) * 100
)
```

    # A tibble: 8 × 3
      Country           `Meet Count` Percentage
      <chr>                    <int>      <dbl>
    1 USA                       2191    99.1   
    2 US Virgin Islands           11     0.498 
    3 Canada                       2     0.0905
    4 Cayman Islands               2     0.0905
    5 UK                           2     0.0905
    6 Costa Rica                   1     0.0452
    7 Germany                      1     0.0452
    8 Ireland                      1     0.0452

Then federation:

``` r
tibble(
  Federation = names(largest_leiden_federations),
  "Meet Count" = as.integer(largest_leiden_federations),
  "Percentage" = as.numeric(largest_leiden_federations) /
    length(largest_leiden_meets) * 100
)
```

    # A tibble: 10 × 3
       Federation `Meet Count` Percentage
       <chr>             <int>      <dbl>
     1 USAPL              1542     69.7  
     2 USPA                238     10.8  
     3 RPS                 136      6.15 
     4 AMP                 106      4.79 
     5 APA                  34      1.54 
     6 APF                  34      1.54 
     7 WRPF                 23      1.04 
     8 NAPF                 18      0.814
     9 IPA                  15      0.678
    10 SPF                  10      0.452

**Discussion:** We can see from the above tables that both algorithms
identify the largest community with the same Country and Federation,
even with different community sizes. Both of the communities do have
different federations associated with them, suggesting that communities
do transcend federations. One important note to keep in mind is that
similar geography and federations does not imply the same lifters are
present in each community. This is further explored in the community
comparison section.

We repeat the above analysis for the lifter-federation network. We
construct the Louvain and Leiden communities for the lifter-federation
network, starting with Louvain below.

``` r
lifter_fed_louvain <- cluster_louvain(lifter_fed_network)

V(lifter_fed_network)$louvain <- as.integer(
  membership(lifter_fed_louvain)
)

tibble(
  Community = names(table(V(lifter_fed_network)$louvain)),
  Count = as.integer(table(V(lifter_fed_network)$louvain))
)
```

    # A tibble: 67 × 2
       Community Count
       <chr>     <int>
     1 1             2
     2 2          6421
     3 3          6656
     4 4         52409
     5 5           969
     6 6         12925
     7 7          1746
     8 8          1141
     9 9         20443
    10 10         1446
    # ℹ 57 more rows

Leiden:

``` r
lifter_fed_leiden <- cluster_leiden(
  lifter_fed_network,
  objective_function = "modularity"
)

V(lifter_fed_network)$leiden <- as.integer(
  membership(lifter_fed_leiden)
)

tibble(
  Community = names(table(V(lifter_fed_network)$leiden)),
  Count = as.integer(table(V(lifter_fed_network)$leiden))
)
```

    # A tibble: 74 × 2
       Community Count
       <chr>     <int>
     1 1             2
     2 2          6455
     3 3          6680
     4 4         52819
     5 5           969
     6 6         10342
     7 7         43369
     8 8          1020
     9 9          1742
    10 10         1138
    # ℹ 64 more rows

We again display various metrics below for each community detection
algorithm:

``` r
tibble(
  Metric = c(
    "Number of Communities",
    "Modularity",
    "Largest Community Size",
    "Median Community Size"
  ),
  Louvain = c(
    length(lifter_fed_louvain),
    modularity(lifter_fed_network, membership(lifter_fed_louvain)),
    max(sizes(lifter_fed_louvain)),
    median(as.numeric(sizes(lifter_fed_louvain)))
  ),
  Leiden = c(
    length(lifter_fed_leiden),
    modularity(lifter_fed_network, membership(lifter_fed_leiden)),
    max(sizes(lifter_fed_leiden)),
    median(as.numeric(sizes(lifter_fed_leiden)))
  )
)
```

    # A tibble: 4 × 3
      Metric                   Louvain    Leiden
      <chr>                      <dbl>     <dbl>
    1 Number of Communities     67        74    
    2 Modularity                 0.838     0.839
    3 Largest Community Size 52409     52819    
    4 Median Community Size   2024      1906.   

**Discussion:** Both algorithms achieved a similar number of
communities, modularity, and largest community size. Compared to the
meet network, the lifter-federation network exhibits a much more coarser
structure. The difference in median can be explained partially by the
small disconnected components present in the lifter-meet network. We
again look at the largest communities both algorithms produced and the
federations associated with each community for both algorithms.

``` r
top_10_fed_louvain <- head(
  sort(sizes(lifter_fed_louvain), decreasing = TRUE), 10
)

top_10_fed_leiden <- head(
  sort(sizes(lifter_fed_leiden), decreasing = TRUE), 10
)

tibble(
  Rank = 1:10,
  "Louvain Community" = names(top_10_fed_louvain),
  "Louvain Size" = as.integer(top_10_fed_louvain),
  "Leiden Community" = names(top_10_fed_leiden),
  "Leiden Size" = as.integer(top_10_fed_leiden)
)
```

    # A tibble: 10 × 5
        Rank `Louvain Community` `Louvain Size` `Leiden Community` `Leiden Size`
       <int> <chr>                        <int> <chr>                      <int>
     1     1 4                            52409 4                          52819
     2     2 12                           52210 13                         51318
     3     3 11                           43765 7                          43369
     4     4 9                            20443 11                         20352
     5     5 13                           19935 14                         19848
     6     6 15                           18771 16                         18589
     7     7 19                           16447 20                         16513
     8     8 18                           16263 19                         15135
     9     9 38                           14811 25                         15006
    10    10 17                           14568 21                         10450

We see that both algorithms produced very similar sized communities.

We look at what federation make up of the largerst communities below,
starting with Leiden:

``` r
largest_leiden_federations_fed <- V(lifter_fed_network)[
  leiden == as.integer(names(top_10_fed_leiden)[1]) & type == TRUE
]

tibble(
  Federation = largest_leiden_federations_fed$Name,
  ParentFederation = largest_leiden_federations_fed$ParentFederation,
)
```

    # A tibble: 4 × 2
      Federation ParentFederation
      <chr>      <chr>           
    1 IPL        "IPL"           
    2 USA-UA     ""              
    3 NPL        ""              
    4 USPA       "IPL"           

Then Louvain:

``` r
largest_louvain_federations_fed <- V(lifter_fed_network)[
  louvain == as.integer(names(top_10_fed_louvain)[1]) & type == TRUE
]

tibble(
  Federation = largest_louvain_federations_fed$Name,
  ParentFederation = largest_louvain_federations_fed$ParentFederation
)
```

    # A tibble: 4 × 2
      Federation ParentFederation
      <chr>      <chr>           
    1 IPL        "IPL"           
    2 USA-UA     ""              
    3 NPL        ""              
    4 USPA       "IPL"           

**Discussion:** The largest components are comprised of the same
federations, as evidenced above. This is not surprising, as USPA was
found to have one of if not the highest degrees in our federation
network, indicating high participation. It is surprising that USAPL did
not make up any part of the large components. This would be something
worth investigating in future work. We now move to comparing the
partitioning of each algorithm and how they agree with each other below.

##### f. Community Comparison

Mutual Information (MI) measures the amount of information that is
common between two partitions. In this case, it measures how much the
community partition algorithms agree with each other, i.e. assign the
same node to the same community (Vinh et al., 2010). Adjusted Mutual
Information (AMI) is essentially a metric that tells us how similar two
partitions are accounting for random change (Vinh et al., 2010).
Normalized Mutual Information (NMI) is a normalized version of MI that
ranges from 0 to 1, 0 indicating no shared information, and 1 indicating
identical information (Vinh et al., 2010). NMI has been questioned in
the literature by Jerde, Kirkley, and Newman, as it may introduce bias
in classification (Jerdee et al., 2025). For the purpose of this study,
both measures allow us to quantify the agreement of communities across
both Leiden and Louvain algorithms. We compare the two algorithm’s below
across both networks.

``` r
tibble(
  Network = c("Lifter-Meet", "Lifter-Federation"),
  AMI = c(
    AMI(V(lifter_meet_network)$louvain, V(lifter_meet_network)$leiden),
    AMI(V(lifter_fed_network)$louvain, V(lifter_fed_network)$leiden)
  ),
  NMI = c(
    NMI(V(lifter_meet_network)$louvain, V(lifter_meet_network)$leiden),
    NMI(V(lifter_fed_network)$louvain, V(lifter_fed_network)$leiden)
  )
)
```

    # A tibble: 2 × 3
      Network             AMI   NMI
      <chr>             <dbl> <dbl>
    1 Lifter-Meet       0.758 0.759
    2 Lifter-Federation 0.955 0.955

**Discussion:** Both networks have significant agreement with each other
across both partitioning algorithms. It is clear that Leiden and Louvain
agree significantly more with each other in the lifter-federation
network, which is consistent with our previous observations of their
community sizes. The lower agreement in the lifter-meet network would
indicate that they partition communities differently, consistent with
our findings above. The AMI and NMI are almost identical for both
networks, meaning that adjusting for chance with AMI has little effect.
Federation communities derived from both algorithms are consistent with
each other compared to meets. This could be due to the fact that
federations are much more coarse than meets.

Now, we compare the community structure between the lifter-meet and
lifter-federation networks. The two networks contain different sets of
nodes, so we restrict the comparison to the 428,666 lifter nodes common
across both networks. We align and aggregate federation lifters by their
federation-associated meet below, and compute the agreements between
Louvain and Leiden partititons, which allow us to quantify how much the
communities derived from meet participation agree with communities
derived from federation participation.

``` r
meet_lifters <- V(lifter_meet_network)[type == FALSE]
fed_lifters <- V(lifter_fed_network)[type == FALSE]

fed_lifters <- fed_lifters[match(meet_lifters$name, fed_lifters$name)]

tibble(
  Algorithm = c("Louvain", "Leiden"),
  AMI = c(
    AMI(meet_lifters$louvain, fed_lifters$louvain),
    AMI(meet_lifters$leiden, fed_lifters$leiden)
  ),
  NMI = c(
    NMI(meet_lifters$louvain, fed_lifters$louvain),
    NMI(meet_lifters$leiden, fed_lifters$leiden)
  )
)
```

    # A tibble: 2 × 3
      Algorithm   AMI   NMI
      <chr>     <dbl> <dbl>
    1 Louvain   0.683 0.684
    2 Leiden    0.700 0.701

**Discussion:** We observe from the above table that federation and meet
communities agree with other a substantial amount, and produce similar
agreements. It can be reasonably inferred that the federation
communities capture a lot of the structure present within the meet
communities. These metrics are limited by the fact that we aggregate
meet participation into federation participation, where we lose some
information about relationships between lifters who competed at the same
meet.

------------------------------------------------------------------------

### Conclusions

To conclude this report, we summarize our key findings and answers to
our objective questions.

When examining participation patterns, we observed that lifters competed
in about 2 to 3 meets on average, and meets contained roughly 38 lifters
on average, with a median of 26. The degree distributions were heavily
skewed to the right, indicating that many lifters competed in a couple
of meets, with the higher degree nodes being larger meets. When looking
at federation participation, most lifters only compete within one
federation, and uneven strength suggests that a small number of
federations have the most participation throughout the entire network.
In addition, frequent competition does not imply participation across
federations.

The network was explored in different ways. Both networks are bipartite,
so they exhibited 0 transitivity. Regarding assortativity, both networks
were disassortative, meaning that high degree nodes connected to low
degree nodes more often, which is to be expected since meets and
federations are expected to be of high degree. The connected components
provided an interesting finding, being that a giant connected component
was present within both networks containing over 99% of vertices for
each network. And, despite low individual participation from lifters,
the broader, global powerlifting community is connected through
extensive affiliation relationships.

Community structure also provided new insights. The federation network
is more coarse compared to the meet network, which was expected due to
meets being associated with a federation. The largest meet communities
were comprised of USPA and USAPL meets. In addition, Louvain and Leiden
algorithms had high agreement with each other when looking at
federations compared to meets. The AMI/NMI values across the lifter-meet
and lifter-federation networks suggest that the federation affiliations
capture a lot of the community structure present within the lifter-meet
network. However, the federation affiliations do not preserve
information about how lifters may compete alongisde each other at the
same meet.

The overall takeway is that the broader powerlifting community has high
connectivity even with low participation from lifters. Distinct
communities do emerge from meet and federation participation, and that
communities derived from federation affiliation capture a lot of the
same information as communities derived from meet participation. The
lifter-meet network preserves a finer granularity of participation
relationships.

------------------------------------------------------------------------

### Future Work

There are many directions that this study lays the groundwork for. A
temporal analysis is the logical next step after a study such as this
one. Since competition data is looked at over the last 20 years, it
would be worthwhile to examine how the sport has grown over the last 20
years. One question that can be answered by such a study is “How does
each federation grow over time?” Another question posed above is “How
did the IPF/USAPL split affect federation participation?” Another
direction is exploring these same communities, but at a finer grained
scale, as was mentioned in the related works section with Italian
powerlifters. One final direction we pose here is a relational
performance analysis, with the intention of answering the question of
“Do lifters of similar strength compete with one another?” There are
many more directions future work can take, some of which include
identifying the athletes, meets, and federations that act as bridges
that connect the global powerlifting community together. Visualizations
using other igraph or other software would also provide valuable insight
into our networks. This study lays the groundwork for further
investigating the broader powerlifting community.

------------------------------------------------------------------------

### References

<div id="refs" class="references csl-bib-body hanging-indent"
data-entry-spacing="0" data-line-spacing="2">

<div id="ref-blondel2008" class="csl-entry">

Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008).
Fast unfolding of communities in large networks. *Journal of Statistical
Mechanics: Theory and Experiment*, *2008*(10), P10008.
<https://doi.org/10.1088/1742-5468/2008/10/P10008>

</div>

<div id="ref-buldu2019" class="csl-entry">

Buldú, J. M., Busquets, J., Echegoyen, I., & Seirul.lo, F. (2019).
Defining a historic football team: Using network science to analyze
guardiola’s F.C. Barcelona. *Scientific Reports*, *9*, 13602.
<https://doi.org/10.1038/s41598-019-49969-2>

</div>

<div id="ref-cappella2024" class="csl-entry">

Cappella, A. (2024). *Analisi delle reti di partecipazione competitiva
nel Powerlifting italiano: Un’applicazione al dataset OpenPowerlifting*
\[Master’s thesis, University of Padua\].
<https://thesis.unipd.it/handle/20.500.12608/77755>

</div>

<div id="ref-csardi2006" class="csl-entry">

Csárdi, G., & Nepusz, T. (2006). The <span class="nocase">igraph</span>
software package for complex network research. *InterJournal*, *Complex
Systems*, 1695. <https://igraph.org>

</div>

<div id="ref-durso2025" class="csl-entry">

D’Urso, P., De Giovanni, L., Federico, L., & Vitale, V. (2025). Network
and attribute-based clustering of tennis players and tournaments.
*Computational Statistics*, *40*, 1689–1712.
<https://doi.org/10.1007/s00180-024-01493-2>

</div>

<div id="ref-ipf2021expulsion" class="csl-entry">

International Powerlifting Federation. (2021a, November 8). *IPF votes
to expel USAPL*.
<https://www.powerlifting.sport/about-ipf/news/news-for-epf/news-detail/ipf-votes-to-expel-usapl>

</div>

<div id="ref-ipf2021affiliate" class="csl-entry">

International Powerlifting Federation. (2021b, November 9).
*Powerlifting America approved as provisional member*.
<https://www.powerlifting.sport/about-ipf/news/news-for-epf/news-detail/powerlifting-america-approved-as-provisional-member>

</div>

<div id="ref-ipf2026" class="csl-entry">

International Powerlifting Federation. (2026). *IPF technical rule
book*. <https://www.powerlifting.sport/rules/codes/info/technical-rules>

</div>

<div id="ref-jerdee2025" class="csl-entry">

Jerdee, M., Kirkley, A., & Newman, M. (2025). Normalized mutual
information is a biased measure for classification and community
detection. *Nature Communications*, *16*, 11268.
<https://doi.org/10.1038/s41467-025-66150-8>

</div>

<div id="ref-newman2003" class="csl-entry">

Newman, M. E. J. (2003). Mixing patterns in networks. *Physical Review
E*, *67*(2), 026126. <https://doi.org/10.1103/PhysRevE.67.026126>

</div>

<div id="ref-openai2026" class="csl-entry">

OpenAI. (2026). *ChatGPT* \[Large language model\].
<https://chatgpt.com/>

</div>

<div id="ref-openpowerlifting2026" class="csl-entry">

OpenPowerlifting. (2026). *OpenPowerlifting dataset* (f93a530c) \[Data
set\]. <https://openpowerlifting.gitlab.io/opl-csv/bulk-csv.html>

</div>

<div id="ref-traag2019" class="csl-entry">

Traag, V. A., Waltman, L., & Eck, N. J. van. (2019). From Louvain to
Leiden: Guaranteeing well-connected communities. *Scientific Reports*,
*9*, 5233. <https://doi.org/10.1038/s41598-019-41695-z>

</div>

<div id="ref-usaplqualifying" class="csl-entry">

USA Powerlifting. (n.d.). *National qualifying totals*.
<https://www.usapowerlifting.com/national-qualifying-totals>

</div>

<div id="ref-usapl2021" class="csl-entry">

USA Powerlifting. (2021, June 7). *Response to the IPF*.
<https://www.usapowerlifting.com/wp-content/uploads/2021/06/Response-to-the-IPF-June-7-2021.pdf>

</div>

<div id="ref-vinh2010" class="csl-entry">

Vinh, N. X., Epps, J., & Bailey, J. (2010). Information theoretic
measures for clusterings comparison: Variants, properties, normalization
and correction for chance. *Journal of Machine Learning Research*, *11*,
2837–2854. <https://jmlr.org/papers/v11/vinh10a.html>

</div>

<div id="ref-wasche2017" class="csl-entry">

Wäsche, H., Dickson, G., Woll, A., & Brandes, U. (2017). Social network
analysis in sport research: An emerging paradigm. *European Journal for
Sport and Society*, *14*(2), 138–165.
<https://doi.org/10.1080/16138171.2017.1318198>

</div>

</div>
