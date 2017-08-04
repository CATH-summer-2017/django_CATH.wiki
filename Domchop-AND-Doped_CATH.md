<a name="top" />

Notice: This page is deprecated and will not be updated any more. Please check [django_CATH.wiki](https://github.com/CATH-summer-2017/django_CATH/wiki/Domchop-AND-Doped_CATH) for any future update.

# Table of Conetents
* [Interim Report](#InterimReport)
* [Notes 19 July](#July-19)
* [Notes 20 July: Lets abandon nDOPE and adopt DOPE](#July-20)
* [Notes 24 July](#July-24)
* [Notes 25 July](#July-25)
* [Slides from 04 Aug](./interim.pdf)


<a name="InterimReport" />

-----
### Interim Report:
[top](#top)

Introduction:
Doped_CATH is a data browser aiming to provide rapid prototyping of data browsing. 

#### Domchop:
One of the major functionality of CATH is to chop newly acquired structures into separated domains to which an evolutionary relation may be assigned. This process is not yet fully automated due to the absence of an algorithmic definition of domain and the inherent subjectivity in structural domain. Nevertheless, manual curation has been very useful in making decisions for tricky cases where existing algorithms become unreliable. The manual curation process is implented on a perl-based platform called "Domchop"

#### Motivation:
During the practice of manual curation (Domchop), we realise the complexity of the chopping varies from case to case. In some cases the structure is completely unpacked (example needed) which supposedly can be rapidly detected using simple algorithms. In other words, the concept of "unpacked" is less ambiguous than the concept of "domain", and should be easier to evaluate algorithmically, based only on the PDB structure of a deposited domain. 

#### Implementation:
The packedness is expressed in a tuple ( atom_count, nbpair_count ) (see Figure), correpsonding to atom count and non-bonding interaction pair count. The non-bonding interaction pair is essentially a pair of atoms that is considered to be interacting with each other (precise criteria unknown yet, but we suspect this is distance-based. That is, if the atoms are close enough  ( < cutoff ), than the pair is recorded as a nbpair ). 

The logic is that a packed structure should yield more non-bonding pair than an unpacked structure, provided that the total number of the atom is unchanged. (see figure) We then go on to test this hypothesis on different version of CATH ( v4.1.0/latest-release and production/putative/daily-release).

There are several points worth noting: 

1. The same algorithm may be performed ot different granularity (residue-wise or atom-wise). Currently hijacked an internal algorithm of Modeller which is atom-wise by default. 

1. This "packedness" is not explicitly dependent on the residue type (while DOPE score does). This feature makes it superior to DOPE-score in conforming with our general principle in domain chopping. In Domchop, we often render the PDB structure using secondary structures only, without displaying any info about the residue. <br/>That is, we are not concerned with the hydrophobicity, polarity, or any physiochemical property of the residue. In contrast, DOPE score explicitly depends on the precise type of the residue and has certain preference on it. For example, exposed hydrophobic residues are heavily penalised while exposed hydrophilic residues are not. We conclude DOPE contains too much information than we need to describe "packedness"

1. Also note CATH's classification is very dependent on secondary structure, for example Cathedral use secondary elements to speed up comparison.

#### Abstraction:



#### Maximise the utility of this approach: 
1. Use packedness to test the structural consistency within a homologous superfamily. A good homsf should appear to be a unimodal distribution. Manual removal of any detected outliers.
1. Explore the implication of the detected linearity between atom_count and nbpair_count. Make mega-plot including all s35's in a single go.
1. Process the pairwise interaction differently. Currently we use a cutoff, but maybe we can do other things to better exploit the information contained. One possible application is to detect multi-chain domain, since this approach is dependent on structural only.
1. The data browser itself is very useful to test any further hypothesis, and can be easily adapted for crosshits.


#### Implementation:
Most of my coding efforts were, devoted to another filtering approach proposed by Dr.Natalie Dawson. The hypothesis is that normalised DOPE (Discrete Optimized Protein Energy), also known as nDOPE or zDOPE, should predict the protein-likeness of any given molecular structure, and flag up unpacked structures (destined to be easy cases) as less protein-like (higher nDOPE). Although I have been able to borrow existing modules from Modeller to calculate nDOPE for a given PDB structure, the output seems insensible in some cases: A single helix can have very low nDOPE, and well-packed structure sometimes give high nDOPE. On a closer inspection, we collected residue-specific nDOPE scores and found that nDOPE penalises exposed hydrophobic residues but not charged residues. The reason for two apparently similar structures to have different nDOPE scores is that the cartoon representation does not contain the hyrdophobicity information any more. Thus I suggest Domchop to color protein in nDOPE score or hydrophobicity score. We can also explore the possibility of using DOPE energy predict the assigned fold class to prevent spurious assignment. 
GF
## To Do:

Tidy up the logic flow: make a good, complete story.

1. What's the motivation? What was the noticed problem? Why is it problematic?

1. What was the proposed solution? What operations were conducted? With which datasets?






#### potential direction:
Whereas in difficult cases (including metabolic assembly, polymerising machinery, spliceosome, transport assembly), even manual inspection cannot easily reach a consensus, where literature/expert advice needs to be consulted. Thus it is desirable to concentrate human efforts on labelling more challenging cases in order to optimise the efficiency of Domchopping. This can be done by filtering the candidate structures algorithmically, or at least sorting them according the predicted task difficulty. Currently Domchop labels each manually chopped structrue with one of "hard","medium","easy", and we hope to use this dataset to test any proposed predictor of task difficulty.



### The reason that DOPE score is not useful for this purpose:

-----
<!-- ![1a02F00_nDOPE](./imgs/1a02F00_nDOPE2.png) -->
<!-- ![1a02F00_hydro](./imgs/1a02F00_hydro2.png) -->
<img src="./imgs/1a02F00_nDOPE2.png" width="340"/>
<img src="./imgs/1a02F00_hydro2.png" width="340"/>

Colored 1a02F00 (left:nDOPE, right:hydrophobicity) nDOPE = -1.87

-----
<!-- ![1favA00_nDOPE](./imgs/1favA00_nDOPE.png)
![1favA00_hydro](./imgs/1favA00_hydro.png)
 -->
<img src="./imgs/1favA00_nDOPE.png" width="340"/>
<img src="./imgs/1favA00_hydro.png" width="340"/>

Colored 1favA00 (left:nDOPE, right:hydrophobicity) nDOPE = +0.77

-----
Another important issue in visualising dataset huge as CATH is to have a good browser. At the start of the nDOPE project, I hacked up a python script that takes in an PDB and return a nDOPE score. The (structure, nDOPE) tuple is then stored in a flat file. I then easily flagged up structures with high nDOPE. However, in order to make sense of the observed nDOPE scores, I had to retrieve the structural information according to the domain_id and need to open different pages at different url. These labours were all simplified when I hacked up a webpage with embedded molecular viewer and meta information using Django, which enabled rapid browsing of multiple entries and displaying superfamily-level statistics. The data browser is useful in reducing the repetitive labour and allowing the user to focus on the critical thinking side. What's more, with superfamily level statistics, we can now test hypotheses on superfamily level, averaging noises from individual structures. In essence, a data browser enables efficient reproducibility, by building up a pipeline and set of routines. 

![browser1](./imgs/browser_1_20_5_170.png)
![browser2](./imgs/browser_1a02F00.png)
![browser3](./imgs/browser_1favA00.png)

#### From this point, there is still plenty of space for thought: 
1. How should we utilise the nDOPised information to verify the homogeneity of a superfamily and flag potential outliers? Or could we use it to filter for potential remote homologies?
2. The key observation so far, is that nDOPE aggregate the information about domain packing, yet it is unclear how this information should be linked to structural homology. Nevertheless, at least we now have an efficient platform to test whatever hypothese that is of interest. For example, if we have hacked up an intermediate sequence search module, we can visualise very rapidly once the data is computed.
3. What will be the major factor affecting nDOPE? What is its distribution across the Class/Topology?
4. Another potential use of nDOPE, is to flag up co-existence of domains, by defining the domain-domain interaction energy. inter_nDOPE = combineDom_nDOPE - (dom1_nDOPE + dom2_nDOPE). Direct visualisation of (nDOPE1+nDOPE2 , internDOPE) should also help. Otherwise we can also use nDOPE to flag up an evolutionary trace from one superfamily into another superfamily where possible.
5. In the light that nDOPE forcefield includes information about hydrophobicity, should we try a different forcefield that suits better our purpose of filtering out unpacked structure? Or should we accept the fact that hydrophilic residues could stay unpacked anyway? Another idea would be using surface-area:volume ratio to identify structure with weird geometry. 


<a name="July-19" />

-----
#### Note 19 July 2017 
[top](#top)

The case study of 4aimA04 has been an important proxy to elucidate the property of nDOPE. Specifically, nDOPE heavily penalises exposed hydrophobic and preferred a packed hydrophobic core.  In detail, 4aimA04 appear to be well-packed based on picturing of its secondary elements, however mysteriously got a very bad/positive nDOPE

<img src="./imgs/2je6I02_4aim04_overlap.png" width="330"/>
<img src="./imgs/2je6I02_4aim04_overlap_dopedcenter.png" width="330"/>

Red:  2je6I02: nDOPE= -0.153
Blue: 4aimA04, nDOPE= 1.223

Right: Blue means better nDOPE, white means worse. (Sticks:2je6I02,  lines: 4aimA04)

It is evident that 4aimA04 has a less packed centre with less hydrophobic interaction. This can also be shown using surface view in Pymol (see Below). "4aimA04" has a cavity inside its middle. (Orginally spotted on PDBsum page, "pore" tab generated by MOLE)

<img src="./imgs/2je6I02_surf.png" width="330"/>
<img src="./imgs/4aimA04_surf.png" width="330"/>

Left: 2je6I02: nDOPE= -0.153; Right:4aimA04, nDOPE= 1.223

Another similar case is [3j81k03](http://www.cathdb.info/version/current/domain/3j81k03/), with an nDOPE=1.918.

We then need to setup a hypothesis on this basis. Whether Evolutionary-related structures should have similar packing will be a point of discussion. Obviously, if the core is conserved over evolution, it will result in a stringent constraint on DOPE. However, if the conservation is in a sheet or non packed structures, additional thoughts are required. Nevertheless, a bad nDOPE frequently means that the structure is incomplete and missing its interaction partner, be it protein, small molecules, ion or other molecules.

<a name="July-20" />

-----
#### Notes on 20 July 2017 : Lets abandon nDOPE and adopt DOPE
[top](#top)

During my exploration of Modeller, it occurs that nDOPE does not correspond to human intuition about the extent of packing. It seems good nDOPE score does not necessitate a well packed structure, or vice versa. Another observation resulted from refining 4aimA04 using the suite from the group who invented RaptorX. The refined structure has a lot lower nDOPE, yet structurally indistinguishable from the unrefined model. On a closer inspection, it seems the DOPE score is related to the number of non-bonded interaction ( the DOPE score is basically summing the energy of these NB-interaction), and exhibits a seemingly linear relationship. 

Thus, I tried to extract unnormalised raw DOPE score using regex. The hypothesis was tested, and the linearity is generally true, with frequent outliers. However these outliers still don't correspond well with human intuition. 

I then went on testing correlation between sequence length and NB-pair, with the hope that packed structures should contain more interacting pairs. In preliminary tests, this is generally true, and I hope to formalise this observation in more detail, by converting the observation into a log-transformed likelihood. However, whether these points are normally distributed, requires further inspection.

<a name="July-24" />

-----
#### Notes on 24 July 2017: 
[top](#top)

Maybe I should write about how to visualise a customised temperature factor on PyMol

Today's task is to finish the embedded interactive scatter plot.

I am also having problem connecting to the samba-shared printer (printer.ucl.ac.uk). 

Managed to calculate scatterplot on-the-fly and embed it with a dynamic tooltip. Wasn't as easy as expected. Had issues with json parsing and variable evaluation with Django template. That is, I am forced to pass the json as a string to the template, but Django auto-escaped it, made it very hard for me to debug. After turning off autoescaping, I managed to call a JSON parser in javascript-side and parse the string back into json. It seems this approach may be susceptible to javascript injection (see this [thread](https://stackoverflow.com/questions/298772/django-template-variables-and-javascript)), but for now I do not understand its implications. 

Apart from these issues, it seems matplotlib and mpld3 broke oftenly if repeatedly called. This symptom is not well documented yet.

Followup: This is fixed by using "Agg" backend
```python
import matplotlib
matplotlib.use('Agg') ### This is crucial to prevent server crash

import matplotlib.pyplot as plt
import mpld3  ### The order of importing makes a big difference
```

It is also desirable to pre-calculate the data for scatterplot, but how this should be managed on the database side remains a problem. Maybe I should create a separate MySQL table to collect individual statistics

The outlier detection is currently on a per-structure basis. We might want to calculate meta-statistics for ranking the purity of superfamily collection for easier navigation. This should be a statistics based on joint distribution of (domain_length,nbpair_count)

* To do: 
  * run this routine over production version of CATH.
  * Devise tests for scatterplot
  * Document the methodology
  * Modularise the scatter-plot functionality.

<a name="July-25" />

-----
#### Notes on 25 July 2017: 
[top](#top)

1. Fixed R-squared issue: 
  the outputed covariance from `np.polyfit( xs,ys, 1,cov = True)` seems different from the covariance matrix of the raw sample , producecd by `np.cov(xs,ys)`. Use of the latter results in a more intuitive statistics that better describes the shape of the joint distribution.
  2. What is the best data I/O routine for my database?:<br/>I am thinking about creating temporary table for experimental statistics. There are two types of stats ATM: 
  3. Structure-based: that is, resulted from a PDB corresponding to a domain_id.
  4. Superfamily-based: that is, meta-stats such as R_squared of the joint distribution of (seq_length , nbpair_count)
    Obviously it is very painful to make a full calculation when you are just experimenting with different receipes for your statistics, when you would need a framework as flexible as possible, and adjust to see whether the output is consistent and useful. <br />
    Once the experiment is finihsed, one would like to integrate this new statistics into the original database. This is best done without changing the original hierarchial database to prevent possible contamination. By keeping statistics to its own table, we can separate the storage of statistics from the storage of hierarchial relations.<br/>
    Strictly speaking, these "stats" only store secondary data derived from structure or superfamily, thus are more like a "cache" than some actual relation. Nevertheless, it seems a plausible way to implement a backend cache system.
2. Actual implementation: <br/>
  First we need a function that generates a statistics based on a input object (a node or a domain). Associate the stat with a name like "nbpair_count" or "domain_length".