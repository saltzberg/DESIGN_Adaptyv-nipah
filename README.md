# DESIGN_Adaptyv-nipah
Work relating to [Adaptyv bio Nipah binder design competition](https://proteinbase.com/competitions/adaptyv-nipah-competition)

The competition goal is to design novel high-affinity binders to the [Nipah glycoprotein](https://www.uniprot.org/uniprotkb/Q9IH62/entry).  Proteins must be <250 amino acids and >10 variations away from any known binder.

Designs will be ranked via [IPSAE](https://github.com/DunbrackLab/IPSAE}

My goal will be to develop smaller binders, <120, for a number of reasons:
* 120 amino acids are signficantly cheaper and faster to make
* Added challenge of obtaining high affinity with a smaller interface
* Differentiation from other designs - I expect designs to be highly biased towards ~250 residue binders based on the competition ranking metric, which should be baised towards larger proteins --> higher interface

## Project Plan:

My approach is broadly organized into the following categories

### Step 1 - Data Gathering
Identify all relevant information that may help in our designs

* X-ray
* EM
* Known binders - sequence, affinity, binding modes
* MSA

### Step 2 - Structural Modeling

* Analyze known binders
  * Assess IPSAE of known binders - correlate to affinity
  * Map binding interfaces / hotspots / common interactions
* Generate structural ensembles of glycoprotein (MD, co-folding, Bio-Emu)
* Generate co-folding models of known binders --> assess similarity.  Do we think "standard" models have value?  

### Step 3 - Natural scaffold design
Using known scaffolds, optimize backbone/sequence

* Generate structural ensembles of known binding modes
* Poly-alaninize and optimize sequence of binder ([ProteinMPNN](https://github.com/dauparas/ProteinMPNN))

### Step 4 - De-novo scaffold design
Design completely de-novo proteins to G

* Identify protein hotspots (demonstrated and predicted)
* [RFDiffusion](https://github.com/RosettaCommons/RFdiffusion) / [BindCraft](https://github.com/martinpacesa/BindCraft), etc... to design novel binders
