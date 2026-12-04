# Notes for the reviewer

## Decisions already applied across all five modules
These were harmonised after translation, so every module uses the same wording. Please change them everywhere if you prefer another term.
- "Best Practice" → **ምርጥ ተሞክሮ**; "Pay Attention" → **ልብ ይበሉ**; "Challenge" (exercise heading) → **ተግዳሮት**
- argument → **አርጉመንት**; bounding box → **የወሰን ሳጥን**; global variable → **ግሎባል ተለዋዋጭ**
- Gregorian months are transliterated (ጃንዋሪ, ኦገስት, …), not Ethiopian months, so dates are not shifted.
- Seasons: ክረምት/በጋ are avoided for northern-hemisphere summer/winter (they mean the Ethiopian rainy/dry seasons); the English is given in brackets instead, e.g. ዊንተር (winter), የበጋ (spring/summer).
- Plot labels, variable names and outputs inside code stay in English, so code runs unchanged and figures render without Ethiopic fonts.
- Problems found in the English source are listed below; they were translated as written, not silently fixed.

## Translator notes, per notebook


## 01_Managing_Software_Dependencies

- Terms not in glossary: package manager = የፓኬጅ አስተዳዳሪ; source code = የምንጭ ኮድ; username = የተጠቃሚ ስም; prompt (`$`) = ጠቋሚ (prompt); current working directory = የአሁኑ የሥራ ፎልደር; general-purpose = ለማንኛውም ዓይነት ሥራ የሚያገለግል. "import ... packages" rendered as ወደ ፕሮግራማችን ማስገባት (not መጫን, which we reserve for install).
- Source: the Contents link text says "Installing a package *within* `pip`" but the heading says "with". Headings containing backticks get no automatic anchor, so explicit `<a id="...">` anchors were added before the two `pip` headings to keep the Contents links working.

## 02_Working_with_Gridded_Climate_Data

- Terms not in glossary: terrestrial water storage = የየብስ ውሃ ክምችት (TWS); latitude / longitude = ኬክሮስ / ኬንትሮስ; coordinate = መጋጠሚያ; dimension = ልኬት; axis = ዘንግ; multi-dimensional array = ባለብዙ ልኬት አሬይ (pl. አሬዮች); collapse (an axis) = መጨመቅ; aggregate = ማጠቃለል; resample/resampling = ዳግም ማጠቃለል (resampling), resampling frequency = የዳግም ማጠቃለያ ድግግሞሽ; lazy evaluation = የዘገየ ስሌት; memory = ሜሞሪ; attribute = አትሪቢዩት; method = ሜተድ; trend = አዝማሚያ; linear regression = ቀጥተኛ ሪግሬሽን; slope / y-intercept = ተዳፋት / የy መቋረጫ; histogram = ሂስቶግራም; time step = የጊዜ ደረጃ. Gregorian month names are transliterated (ኤፕሪል, ኦክቶበር, ሜይ), not Ethiopian months.
- Unsure: c29 "collapse" → *እንድንጨምቅ*, c57 "ከዘንጎቻችን አንዱን ጨመቅነው". Please check this sounds natural.
- Source issues (translated as written, except where noted):
  - c13: "The most Assessment Report (AR6)" is read as "most recent". "since between 2006 and 2018" is rendered as "from 2006 to 2018".
  - c32/c33: subtracting 180 from 0–360 longitudes relabels the grid; it does not wrap it. The data at Greenwich become "-180", so later selections (Sacramento, Western U.S. box) may point at the wrong place. Suggest raising this with the course author.
  - c70 mentions `coarsen()`, which is never introduced in this lesson.
  - c75 comment says "skipping the first year (2002)" but the code does not skip it.
  - Typos in English: "stip" (c41), "datsets" (c74), "unecessary" (c100); `</red>` closing tag in "Pay Attention" headings (kept unchanged).

## 03_Climate_and_Drought_Indices

- Terms not in glossary: bucket model = የባልዲ ሞዴል; Split-Apply-Combine kept in English, glossed once as (መከፋፈል–መተግበር–ማዋሃድ); quarter = ሩብ ዓመት; aggregation function = የማጠቃለያ ፋንክሽን; argument = አርጉመንት; conditional expression = የሁኔታ መግለጫ; timestamp = የጊዜ ማኅተም; Challenge = ተግዳሮት; Best Practice = ምርጥ ተሞክሮ; Pay Attention = ትኩረት ይስጡ; More resources = ተጨማሪ ምንጮች; PDSI = ፓልመር የድርቅ ክብደት መለኪያ (English name kept in brackets); SPEI kept as the acronym plus the English name.
- c7: the "lazy" joke is kept as «lazy»፣ ሰነፍ, because የዘገየ ስሌት does not itself sound negative. Please check.
- Source issues (translated as written):
  - c17/c19: Q1 is described as "January through April"; Q1 is January–March.
  - c4: says the files cover 2014 through 2023, but the file name is 2014-2024 and c25/c37 say the data run to May 2024.
  - c32: the TerraClimate file is named `35.3709N_-1.3218W`, but Tiaret is at about 1.32°E. This may be a sign error.
  - "the the" (c19) and "in each" with "year" missing (c25). Ault 2020 and Wu 1997 are listed but not cited in the text.

## 04_Processing_Long_Climate_Data_Records

Terms not in glossary (also used in 05): concurrent processing / concurrency = ተጓዳኝ ማቀናበር / ተጓዳኝነት; sequential = ቅደም ተከተላዊ; chunk = ቁራጭ; block = ብሎክ; bottleneck = ማነቆ; memory = ሜሞሪ (loanword, preferred over ማህደረ ትውስታ); CPU-/memory-/I/O-bound = በCPU/በሜሞሪ/በግብዓት-ውጤት የተገደበ; clock speed = የሰዓት ፍጥነት; thread = ትሬድ; lazy evaluation = የዘገየ ስሌት; docstring = ዶክስትሪንግ; assertion = ማረጋገጫ; vectorization / vectorized function = ቬክተራይዜሽን / ቬክተራይዝድ ፋንክሽን; decomposition = መከፋፈል; wall time = የግድግዳ ሰዓት ጊዜ; profiling = (የሀብት ፍጆታን) መለካት; overhead = ተጨማሪ ጫና; scheduler = የሥራ አደላዳይ; process = ፕሮሰስ; mapping a function = ማፕ ማድረግ; argument = አርጊዩመንት; method = ሜተድ; tuple = ቱፕል; dimension = ልኬት; axis = ዘንግ; coordinates = መጋጠሚያዎች; time step = የጊዜ እርምጃ; TOA radiation = ከከባቢ አየር አናት ላይ ያለ (የፀሐይ) ጨረር; sunset hour angle = የፀሐይ መጥለቂያ ሰዓት ማዕዘን; solar declination = የፀሐይ ዝንባሌ; nearest-neighbor interpolation = የቅርብ ጎረቤት ኢንተርፖሌሽን; resample = ዳግም ናሙና መውሰድ; P/PET ratio = የዝናብ-ለ-PET ጥምርታ; callout headings: Best Practice = ምርጥ ተሞክሮ, Pay Attention = ልብ ይበሉ, Challenge = ፈተና.
- Gregorian month names are transliterated (ሜይ, ጃንዋሪ, ኤፕሪል) rather than using Ethiopian months, to avoid confusion. Tiaret = ቲያሬት (Tiaret).
- "embarrassingly parallel" kept in English (bold) with a gloss (c66); please check the gloss.
- Unsure: c2 "I/O-Bound (Input/Output-Bound፣ በግብዓት/ውጤት የተገደቡ)" wording; c110 "as Earth's tilt changes" rendered as the Earth's tilt relative to the sun changing.
- Comment `# [MJ m-2 day-1]` (c22) is a units tag and stays as is.
- Contents links with "(", ":" or backticks (c21, c42, c93) needed hand-added `<a id>` anchors, because nbseg.py does not create them for such headings. Same in 05 (c2, c4, c30).
Possible problems in the English source (code untouched):
- c22 code: `earth_sun_dist = 1 + 0.0033 * cos(...)`; FAO eq. 23 uses 0.033. The same is in 05's script.
- c26 says R_A is "mm H2O equivalent per month", but the function and docstrings use mm day-1. c92's docstring swaps T2MMIN/T2MMAX descriptions.
- c9: the search is 2024-01-01 to 2024-05-31 (152 days), but the text says 122 days.
- c109 (and 05 c26): MERRA-2 point for Tiaret uses lon = -1.32, but Tiaret is about 1.32°E (the CHIRPS box is 0.8–1.8°E).
- c2 "Moore's Law ... CPU clock speeds double": Moore's law is about transistor counts. Translated as written.
- c0 contents omit the "Inferring hydrologic drought" section (c108). c122 link "docs.xarray.dev/..." has no https://.
- Typos in the English, silently fixed in the meaning: embarassingly, esitmate, Rememeber, intution, "chunks to with", "multiple two arrays", "If that is hard to,", "providing assigning".

## 05_Creating_a_Reproducible_Climate_Data_Analysis

- Same terms as 04. Added: statement = መግለጫ (`import` መግለጫ); import (verb) = import ማድረግ (kept the keyword); file extension = የፋይል ቅጥያ; string = ሕብረቁምፊ; file tree = የፋይል ዛፍ; interactive session = በይነተገናኝ ክፍለ ጊዜ; property / attribute = ባሕርይ.
- "Winter" = ዊንተር (winter) ወቅት (c7, c38). I avoided ክረምት because in Ethiopia it means the June–September rainy season. Please confirm.
- The fenced code blocks in c2/c4/c5 (with their English comments and docstrings) are unchanged, as the brief requires.
English source issues: c30 "also a `DatetimeAccessor`" is missing "has"; c6 "exected" and "This will someone figure out" (missing "help"); c35 comment "time access" should be "time axis".
