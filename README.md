> **ይህ የ[«Computational Climate Science»](https://github.com/OpenClimateScience/M2-Computational-Climate-Science) ሞጁል የአማርኛ ትርጉም ነው።** *This is the Amharic translation of the [Computational Climate Science](https://github.com/OpenClimateScience/M2-Computational-Climate-Science) module.*

[![DOI](https://zenodo.org/badge/742518754.svg)](https://zenodo.org/doi/10.5281/zenodo.13820296)


M2: የኮምፒውተር የአየር ንብረት ሳይንስ
=================================

> የቦታና የጊዜ ባሕርያት ያሏቸውን ፍርግርጋዊ የአየር ንብረት የመረጃ ስብስቦች እንዴት መተንተን እንችላለን? የአየር ንብረት ተለዋዋጭነት እንዴት ይለካል? በሞዴልስ እንዴት ይወከላል?

የ[ክፍት የአየር ንብረት ሳይንስ ሥርዓተ ትምህርታችን](https://openclimatescience.github.io/am/curriculum) ሁለተኛው ሞጁል ተማሪዎች ከፍርግርጋዊ (gridded) የአየር ንብረት የመረጃ ስብስቦች ጋር ለመሥራት እንዲዘጋጁ ያደርጋል።
**ይህን ሞጁል ሲያጠናቅቁ የሚከተሉትን ማድረግ ይችላሉ፦**

- ለሚቲዎሮሎጂያዊ ድርቅ፣ ለአፈር እርጥበት ድርቅ፣ ለከባቢ አየር የውሃ ፍላጎት እና ለአፈር የውሃ ሚዛን ምን ዓይነት መለኪያዎች (indices) እንዳሉ ማወቅ።
- ረጅም የአየር ንብረት መረጃ መዛግብትን ጨምሮ ትልልቅ የአየር ንብረት የመረጃ ስብስቦችን በብቃት መጫንና መተንተን።
- የድርቅ መለኪያ ማስላት።


ማውጫ
--------------

1. [ጥገኛ ሶፍትዌሮችን (software dependencies) ማስተዳደር](https://github.com/OpenClimateScience/M2-Computational-Climate-Science-AM/blob/main/notebooks/01_Managing_Software_Dependencies_AM.ipynb)
2. [ከፍርግርጋዊ የአየር ንብረት መረጃ ጋር መሥራት](https://github.com/OpenClimateScience/M2-Computational-Climate-Science-AM/blob/main/notebooks/02_Working_with_Gridded_Climate_Data_AM.ipynb)
3. [የአየር ንብረትና የድርቅ መለኪያዎች](https://github.com/OpenClimateScience/M2-Computational-Climate-Science-AM/blob/main/notebooks/03_Climate_and_Drought_Indices_AM.ipynb)
4. [ረጅም የአየር ንብረት መረጃ መዛግብትን በተጓዳኝ ማቀናበር](https://github.com/OpenClimateScience/M2-Computational-Climate-Science-AM/blob/main/notebooks/04_Processing_Long_Climate_Data_Records_AM.ipynb)
5. [ሊደገም የሚችል የአየር ንብረት ትንተና መሥራት](https://github.com/OpenClimateScience/M2-Computational-Climate-Science-AM/blob/main/notebooks/05_Creating_a_Reproducible_Climate_Data_Analysis_AM.ipynb)


እንዴት እንደሚጀምሩ
---------------

[የመጫኛ መመሪያችንን እዚህ ይመልከቱ።](https://github.com/OpenClimateScience/M1-Open-Climate-Data-AM/blob/main/HOW_TO_INSTALL.md)

በዚህ ሪፖዚተሪ (repository) ውስጥ ያሉትን ኖትቡኮች [Github Codespaces](https://docs.github.com/en/codespaces/overview)ን በመጠቀም ወይም እንደ [VSCode Dev Container](https://code.visualstudio.com/docs/devcontainers/containers) ማስኬድ ይችላሉ። ኮንቴይነርዎ መሥራት ከጀመረ በኋላ Jupyter Notebookን እንደሚከተለው ያስጀምሩ፦

```sh
# Create your own password when prompted
jupyter server password

# Then, launch Jupyter Notebook; enter your password when prompted
jupyter notebook
```

**ለመልመጃዎቹ የሚያስፈልጉትን የPython ላይብረሪዎች የ`pip` ፓኬጅ አስተዳዳሪን (package manager) በመጠቀም መጫን ይችላሉ፦**

```sh
pip install xarray netcdf4 dask
```


የትምህርቱ ውጤቶች
-----------------

- ትርጉም ያላቸው ግን አጭር የፋይልና የፎልደር ስሞችን ይጠቀማል። ከሚከተሉት ስልቶች አንዱን ይጠቀማል፦ የጊዜ ማኅተሞች (timestamps)፣ የሂደት ተዋረድ (process hierarchy) ወይም በፋይል ስም ውስጥ የሚካተት ሜታዳታ (filename metadata)። (CC1.3)
- የግራፊክ የተጠቃሚ በይነገጽን (GUI) እና የትዕዛዝ መስመር በይነገጽን (CLI) በመጠቀም በፋይል ሥርዓት ውስጥ መንቀሳቀስ ያውቃል። (CC1.4)
- በኮድ፣ በውጤቶችና በሜታዳታ መካከል ያለውን ግንኙነት ይመዘግባል። (CC1.5)
- ሶፍትዌሮችንና ጥገኛ ሶፍትዌሮችን (dependencies) ለመጫንና ለማስተዳደር የፓኬጅ አስተዳዳሪ ይጠቀማል። (CC1.10)
- የቁጥር መረጃ ዓይነቶች በኮምፒውተር ውስጥ እንዴት እንደሚወከሉ ይረዳል። (CC2.1)
- ባለ ብዙ ልኬት አሬይዎችን (multidimensional arrays) እና በቦታ፣ በጊዜና በበርካታ ተለዋዋጮች የተዋቀሩ የመረጃ ስብስቦችን ለመወከል ያላቸውን ጥቅም ይረዳል። (CC2.3)
- የአንድን የኮምፒውቲንግ የሥራ ሂደት (workflow) የሀብት ፍጆታ ይለካል (profiling)። (CC2.5)
- የተለያዩ የተጓዳኝነት (concurrency) ዓይነቶችን፣ እንዲሁም በማስተላለፍ አቅም (throughput) ወይም በሜሞሪ የተገደበን የኮምፒውቲንግ የሥራ ሂደት እንዴት ማስፋት እንደሚቻል ይረዳል። (CC2.6)
- በምክንያታዊ ትንተና (deduction)፣ በprint መግለጫዎች፣ በማቆሚያ ነጥቦች (breakpoints) ወይም በይነተገናኝ ዲባገር (debugger) በመጠቀም በኮምፒውቲንግ የሥራ ሂደት ውስጥ ያሉ ስህተቶችን ማረም (debug) ይችላል። (CC2.7)
- በሳይንሳዊ ሥራዎች ውስጥ ጥቅም ላይ የሚውሉትን የተለያዩ የተዋቀሩ የመረጃ ስብስቦች ዓይነቶች ያውቃል፤ ከእነዚህም መካከል የቦታ መረጃ ስብስቦች (ራስተርና ቬክተር) እና ተዋረዳዊ የመረጃ ስብስቦች (ለምሳሌ፣ HDF5፣ netCDF4) ይገኙበታል። (CC2.8)
- የኮምፒውቲንግ የሥራ ሂደቶች በመስመር ውስጥ አስተያየቶችም ሆነ በውጫዊ ሰነዶች (documentation) ይሰነዳሉ። (CC4.3)
- የጎንዮሽ ውጤት (side effects) የሌላቸውን አጭርና ቀላል ፋንክሽኖችን ይጽፋል። (CC4.9)


ጥቅም ላይ የዋሉ የአየር ንብረት የመረጃ ስብስቦች
---------------------

- [ከNASA GRACE እና GRACE-FO ተልዕኮዎች የተገኘ የምድር የውሃ ክምችት መዛባት (terrestrial water storage anomalies)](https://podaac.jpl.nasa.gov/dataset/TELLUS_GRAC-GRFO_MASCON_CRI_GRID_RL06.1_V3)
- ለአፍሪካ የተዘጋጀ ወርሃዊ የዝናብ ግምት፣ ከ[Climate Hazards Group InfraRed Precipitation with Station (CHIRPS) የመረጃ ስብስብ](https://www.chc.ucsb.edu/data/chirps)
- ወርሃዊ ሊኖር የሚችል ትነትና የዕፅዋት ትንፋሽ (potential evapotranspiration, PET) መረጃ ከ[TerraClimate](https://climatedataguide.ucar.edu/climate-data/terraclimate-global-high-resolution-gridded-temperature-precipitation-and-other-water)
- ዕለታዊ አማካይ፣ ዝቅተኛ እና ከፍተኛ የአየር ሙቀት ከ[NASA Global Modeling and Assimilation Office MERRA-2 ዳግም ትንተና (re-analysis) የመረጃ ስብስብ](https://gmao.gsfc.nasa.gov/reanalysis/MERRA-2/)


ምስጋና
----------------

ይህ ሥርዓተ ትምህርት የተዘጋጀው ከNASA Transition to Open Science (TOPS) Training ፕሮግራም በተገኘ የገንዘብ ድጋፍ (80NSSC23K0864) ነው፤ ይህም ፕሮግራም የ[NASA TOPS Program](https://nasa.github.io/Transform-to-Open-Science/) አካል ነው።
