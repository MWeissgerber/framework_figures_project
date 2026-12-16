# Toward Climate-Smart Rewilding: An Integrated Framework for Biodiversity, Climate Change, and Society

### Study overview

Rewilding aims to restore complex, self-sustaining ecosystems by rebuilding ecological processes and reducing long-term human control. However, rewilding strategies are often assessed mainly through their biodiversity outcomes, while their contributions to climate change mitigation, climate adaptation, and human well-being receive less systematic consideration.

This study develops a climate-smart rewilding framework that brings these dimensions together. Using Europe as a case study, it combines biodiversity recovery with carbon sequestration, ecosystem resilience to climate change, wildlife-based tourism opportunities, and the risk of livestock-predator conflict. The framework is designed to identify where these objectives reinforce one another, where trade-offs are likely, and which interventions may be most appropriate in different regional contexts.

### Why this matters

Restoration strategies optimized for a single objective can produce unintended consequences. Carbon-focused interventions may deliver rapid biomass gains while simplifying ecosystems, whereas biodiversity-focused actions may provide weaker or slower climate mitigation benefits. Rewilding is therefore not automatically climate-smart: its outcomes depend on the ecological process being restored, the climatic setting, the surrounding land-use context, and the distribution of benefits and risks among people.

By evaluating biodiversity, climate, and society together, this framework supports restoration planning that moves beyond single metrics and explicitly considers synergies, constraints, and opportunity costs.

### Conceptual framework

The framework builds on three foundational ecological processes targeted by rewilding:

1. **Trophic complexity** - restoring species interactions and community composition, for example through the recovery or reintroduction of large herbivores and predators.

2. **Dispersal and connectivity** - improving ecosystem structure by removing barriers, reconnecting habitats, and enabling species to track suitable conditions as climates shift.

3. **Stochastic disturbances** - restoring ecosystem functions associated with more natural disturbance regimes, including grazing, flooding, fire, and other dynamic processes.

Changes in these processes influence biodiversity recovery and can generate outcomes for climate mitigation, climate adaptation, and society. The framework therefore evaluates both positive outcomes, such as carbon storage, ecosystem resilience, recreation, and rural economic opportunities, and potential risks, including wildfire, competing land uses, and human-wildlife conflict.

### Repository scope

This repository contains the data-processing and analytical workflow used to reproduce Figures 3 and 4 of the article and the associated supplementary figures. The `.Rmd` files document the analysis and figure-generation procedures; further methodological details and assumptions are provided in the paper's supplemental information.

The framework is demonstrated through three spatially explicit applications. Each combines:

- a **current biodiversity component**, represented by ecosystem function, ecosystem structure, or community composition;
- a **potential rewilding intervention**, such as farmland abandonment or wildlife range expansion; and
- a **rewilding outcome**, represented by a climatic or socio-economic benefit or risk.

These layers are mapped separately and then overlaid to identify areas of ecological significance, rewilding opportunity, and potential synergy or conflict. The analyses illustrate the framework rather than provide a formal spatial optimization.

### Analytical workflow and data

#### 1. Climate change mitigation

**Current ecological condition.** Areas with relatively low human appropriation of net primary production (HANPP) were used to represent lower-intensity land use and more natural disturbance regimes. The analysis used the European HANPP dataset developed by Plutzar et al. (2016), adapted to cover the complete study area. The original data are available from the [BOKU Institute of Social Ecology](https://boku.ac.at/wiso/isec/data-download). A newer global HANPP time series is available from [Matej et al. (2025)](https://www.nature.com/articles/s41597-025-04788-1), but was not used in the published analysis.
Full reference: 
C. Plutzar, C. Kroisleitner, H. Haberl, T. Fetzel, C. Bulgheroni, T. Beringer, P. Hostert, T. Kastner, T. Kuemmerle, C. Lauk, C. Levers, M. Lindner, D. Moser, D. Müller, M. Niedertscheider, M. L. Paracchini, S. Schaphoff, P. H. Verburg, P. J. Verkerk, and K.-H. Erb, "Changes in the spatial patterns of human appropriation of net primary production (HANPP) in Europe 1990-2006," Regional Environmental Change, vol. 16, no. 5, pp. 1225-1238, 2016. (https://boku.ac.at/wiso/isec/data-download) Those data were adapted to fill the entire area (original dataset limited to the EU). We chose those data for their regional precision. 
Matej, S., Weidinger, F., Kaufmann, L., Roux, N., Gingrich, S., Haberl, H., ... & Erb, K. H. (2025). A global land-use data cube 1992–2020 based on the Human Appropriation of Net Primary Production. Scientific Data, 12(1), 511. and download at https://www.nature.com/articles/s41597-025-04788-1 

**Potential rewilding intervention.** Agricultural abandonment was mapped using the 1-km projections of Ceaușu et al. (2015), produced with the Dyna-CLUE land-use model under four VOLANTE socio-economic scenarios. These scenarios represent alternative trajectories of agricultural practices, urban expansion, policy, and governance. Grid cells were retained as potential rewilding areas when abandonment occurred under at least one scenario. The underlying modeling approach is described by [Verburg and Overmars (2009)](https://doi.org/10.1007/s10980-009-9355-7).
Full reference: 
Ceaușu, S., Hofmann, M., Navarro, L. M., Carver, S., Verburg, P. H., & Pereira, H. M. (2015). Mapping opportunities and challenges for rewilding in Europe. Conservation Biology, 29(4), 1017-1027. They employed the Dyna-CLUE land-use change model at a 1 km resolution (Verburg, P. H., & Overmars, K. P. (2009). Combining top-down and bottom-up dynamics in land use modeling: Exploring the future of abandoned farmlands in Europe with the Dyna-CLUE model. Landscape Ecology, 24(9), 1167–1181. https://doi.org/10.1007/s10980-009-9355-7) under four socio-economic VOLANTE scenarios. These scenarios capture alternative trajectories of agricultural practices, urban expansion, and policy frameworks across Europe, allowing for the identification of areas most susceptible to farmland abandonment under divergent socio-economic and governance conditions.
The original data distinguishes 4 categories: 1 = one scenario of abandonment is happening, 2 = two scenarios of abandonment are happening, 3 = three scenarios of abandonment are happening, 4 = four scenarios of abandonment are happening. We decided to include all cases where at least one scenario was happening.

**Rewilding outcome.** Climate mitigation potential was evaluated using estimates of potential and unrealized carbon storage in aboveground biomass, belowground biomass, and soil organic carbon from [Walker et al. (2022)](https://doi.org/10.1073/pnas.2111312119). Potential carbon storage was mapped, while unrealized storage was used to estimate the additional carbon that could be retained if projected abandonment were realized. The complete source dataset is available through [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DSDDQK).
Full reference: 
Walker, W.S., S.R. Gorelik, S.C. Cook-Patton, A. Baccini, M.K. Farina, K.K. Solvik, P.W. Ellis, J. Sanderman, R.A. Houghton, S.M. Leavitt, C.R. Schwalm, and B.W. Griscom. 2022. The global potential for increased storage of carbon on land. Proceedings of the National Academy of Sciences.doi: 10.1073/pnas.2111312119

#### 2. Climate change adaptation

**Current ecological condition.** Structural connectivity was represented by effective mesh size ($m_{\mathrm{eff}}$), which measures the probability that two randomly selected locations occur within the same connected habitat patch, expressed as an equivalent area:

m_eff     =    (1/A_total)  ∑(i=1)^n(Ai^2)     =    1/A_total (A1^2 + A2^2 + ⋯ + Ai^2 + ⋯ + An^2)

where A_total is the total area of the landscape, n is the number of habitat patches, and Ai is the area of patch i. This formulation expresses the probability that two randomly chosen points within the landscape fall within the same patch, multiplied by the total area, thereby yielding an area-equivalent measure of connectivity. Larger values of meff indicate fewer or larger barriers and, consequently, a more connected landscape. 

Effective mesh size was calculated in a 10 x 10 km moving window using ESA land-cover data and infrastructure information from [OpenStreetMap](https://www.openstreetmap.org/). Movement barriers included rivers, lakes, permanent ice and snow, built-up areas, linear infrastructure, and intensive agriculture. Values were normalized from 0 to 1, with $m_{\mathrm{eff}} \geq 0.8$ classified as highly connected.

**Potential rewilding intervention.** The same agricultural-abandonment layer used in the mitigation analysis was applied to identify land that could potentially be restored as habitat or incorporated into climate-tracking corridors.

**Rewilding outcome.** Climate adaptation potential was represented by climate velocity, following [Loarie et al. (2009)](https://doi.org/10.1038/nature08649). Annual mean temperature (BIO1) was obtained from WorldClim 2.1 at 30-arc-second resolution. Historical conditions for 1970-2000 were compared with CMIP6 projections for 2061-2080 from CMCC-ESM2 under SSP2-4.5. The annualized temporal temperature gradient was related to the spatial temperature gradient to estimate the rate at which climatic conditions are displaced across the landscape. Additional information on the climate surfaces is provided by [Fick and Hijmans (2017)](https://doi.org/10.1002/joc.5086).
Full reference: 
Loarie, S. R., Duffy, P. B., Hamilton, H., Asner, G. P., Field, C. B., & Ackerly, D. D. (2009). The velocity of climate change. Nature, 462(7276), 1052–1055. https://doi.org/10.1038/nature08649
Fick, S. E., & Hijmans, R. J. (2017). WorldClim 2: New 1‐km spatial resolution climate surfaces for global land areas. International Journal Climatology, 37(12), 4302–4315. https://doi.org/10.1002/joc.5086

#### 3. Social benefits and risks of wildlife recovery

**Current ecological condition.** Community composition was represented using European large-mammal distributions from Fernández et al. (2020), *Boosting Ecological Restoration for a Wilder Europe*. The source database includes Alpine ibex, brown bear, chamois, elk, European bison, Eurasian lynx, gray wolf, Iberian ibex, Iberian lynx, Pyrenean chamois, red deer, reindeer, roe deer, wild boar, and wild goat.

The tourism analysis used eight focal species: Alpine ibex, brown bear, elk, European bison, Eurasian lynx, gray wolf, Iberian ibex, and Iberian lynx. The conflict analysis focused on brown bear and gray wolf.

**Potential rewilding intervention.** Potential range expansion was estimated from the distance between currently unoccupied cells and the nearest occupied cell. Records coded as uncertain presence were treated as absence (initial code: 0 = species absent, 1 = species present and 9 = species uncertain presence). For each unoccupied 10 x 10 km cell, colonization probability declined exponentially with distance ($d$), using a 60-km half-distance based on wolf dispersal:

1/exp((log(2)/60) distance) 

Cells already occupied were assigned no additional colonization probability. At a distance of 10 km, the maximum probability for the nearest unoccupied cell is approximately 0.89.

Full reference:
Fernández, N., Torres, A., Wolf, F., Quintero, L., & Pereira, H. M. (2020). Boosting Ecological Restoration for a Wilder Europe. Halle-Wittenberg: German Centre for Integrative Biodiversity Research (iDiv) and Martin-Luther-Universität
 
**Social benefit: wildlife tourism.** Tourism potential combines current and projected large-mammal occurrence with human population density and people's willingness to travel to observe wildlife. The willingness-to-travel distribution follows [Giergiczny et al. (2022)](https://doi.org/10.1038/s41598-022-17862-0). A complementary lognormal cumulative distribution function and spatial convolution were used to estimate the number of potential visitors reaching each cell.
Full reference: 
Giergiczny, M., Swenson, J. E., Zedrosser, A., & Selva, N. (2022). Large carnivores and naturalness affect forest recreational value. Scientific Reports, 12(1), 13692. https://doi.org/10.1038/s41598-022-17862-0

**Social risk: livestock-predator conflict.** Conflict risk was estimated by overlaying potential brown bear and gray wolf expansion with the density of cattle, sheep, and goats, together with reindeer occurrence in Scandinavia. Livestock distributions were obtained from Gilbert et al. (2018):

- [Cattle density](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/GIVQ75)
- [Sheep density](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/BLWPZN)
- [Goat density](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/OCPH42)

Full reference: 
Gilbert, M., Nicolas, G., Cinardi, G., Van Boeckel, T. P., Vanwambeke, S. O., Wint, G. R. W., & Robinson, T. P. (2018). Global distribution data for cattle, buffaloes, horses, sheep, goats, pigs, chickens and ducks in 2010. Scientific Data, 5(1), 180227

### Study area and supporting layers

The analyses cover most of Europe but do not extend into Russia, Belarus, Ukraine, or Moldova. Supporting spatial layers include national boundaries, the broader European study boundary, and coastlines.

### Main findings

#### 1. Abandoned farmland could provide substantial, but context-dependent, carbon benefits

The modeled overlap between projected farmland abandonment and unrealized carbon storage indicates the potential to sequester approximately 3.4 Pg C under rewilding scenarios. Important opportunity areas occur in the Apennines and Sicily, the Alps and southeastern France, northern Iberia, Poland, Slovakia, Bulgaria, Romania, western Britain, and Ireland. These gains are not risk-free: vegetation recovery may increase fuel loads or favor invasive species in some regions, highlighting the potential need for natural grazing, prescribed fire, or other adaptive measures.

#### 2. Climate-adaptation priorities are concentrated in rapidly changing landscapes

Areas combining relatively high structural connectivity with high climate velocity are concentrated in northeastern Europe, particularly Poland, the Baltic States, Finland, and parts of Sweden, with additional areas in Ireland. Restoring or maintaining large-scale corridors in these regions could help species respond to rapid climatic displacement. Mountain systems in southern Europe generally show lower climate velocity but remain important as relatively stable climatic refugia.

#### 3. Wildlife recovery creates geographically distinct opportunities and risks

Wildlife-tourism potential is strongest in accessible regions where large mammals are recovering, including southern Germany, Switzerland, Austria, northern Iberia, southern France, and northern Italy. In contrast, higher livestock-predator conflict risk occurs in northern Spain, Italy, Romania, and parts of the Balkans, especially Greece. The uneven distribution of these outcomes shows why social benefits cannot be assumed to compensate automatically for local costs.

#### 4. Complete multi-benefit opportunities are geographically limited

Several benefits converge in eastern Germany, Poland, the eastern Czech Republic, Slovakia, western Hungary, Romania, and Bulgaria. Additional hotspots occur in the French Alps, northern Iberia, northern Denmark, southern Sweden, and southern Finland. However, areas where all assessed benefits coincide are relatively rare and occur mainly in eastern Europe, with smaller clusters in the Apennines and southern France.

### Interpretation and conservation relevance

Rewilding can contribute simultaneously to biodiversity recovery, climate mitigation, climate adaptation, and human well-being, but these benefits do not arise automatically or occur in the same places. Climate-smart rewilding therefore requires spatially explicit, multi-objective planning that identifies both synergies and unavoidable trade-offs rather than attempting to maximize every outcome everywhere.

The framework offers a practical basis for screening restoration opportunities under the Kunming-Montreal Global Biodiversity Framework and the EU Nature Restoration Regulation. It can help policymakers, practitioners, and communities identify where rewilding is most likely to deliver multiple benefits and where safeguards, compensation, or alternative interventions may be needed.

Because the continental analyses rely partly on broad-scale proxies, their outputs should not be interpreted as prescriptive priority maps. Regional applications should refine the indicators, incorporate local ecological and socio-economic knowledge, establish measurable success criteria, and use long-term monitoring and adaptive management.

### Reproducing the analyses

The data required to reproduce the main and supplementary figures can be downloaded from the [Zenodo repository](https://doi.org/10.5281/zenodo.20265711).

Create the following folders in the repository root:

- `data/`
  - `raw/`
  - `intermediate/`

Place the downloaded source data in `data/raw/`. The workflow generates or stores processed layers in `data/intermediate/`. Consult the `.Rmd` files for the analysis sequence and the supplemental information for complete methodological details and assumptions.

### Publication and citation

- **Published article:** [Stark et al. (2026), *One Earth*](https://doi.org/10.1016/j.oneear.2026.101704)
- **Data and code:** [Zenodo repository](https://doi.org/10.5281/zenodo.25096305)

Stark, G., Weissgerber, M., Fernández, N., et al. (2026). Toward climate-smart rewilding: An integrated framework for biodiversity, climate change, and society. *One Earth*, 9, 101704. https://doi.org/10.1016/j.oneear.2026.101704

### Authors

Gavin Stark, Magali Weissgerber, Néstor Fernández, Laura C. Quintero-Uribe, Marek Giergiczny, Nikolaj Rauff Poulsen, Nacho Villar, Bjorn Mols, Elisabeth S. Bakker, Angus Monro Smith, Georg Winkel, Diogo Alagador, José M. Rey-Benayas, Josep Maria Espelta, Miriam Selwyn, Lluís Brotons, Tatiana Kluvankova, Stanislava Brnkalakova, Judith Kloibhofer, Reinhard Prestele, Henrik G. Smith, Alba Lázaro-González, Robert Buitenwerf, Elena A. Pearce, Jens-Christian Svenning, Joana Santana, Pedro Beja, Francisco Moreira, Sven Wunder, Miroslav Svoboda, Vlado Vancura, Almut Arneth, Arndt Hampe, and Henrique M. Pereira.

Gavin Stark and Magali Weissgerber contributed equally to this work.