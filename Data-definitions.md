## Particle Analysis

|Field name | Description | Unit | Type | Can be null? |
|-----------|-------------|------|------|--------------|
|#|Row number|None|Integer|No|
|Id|Particle ID, prefixed with a letter to indicate subanalysis. E.g. A1-100, B1-B100 | None | Text | No|
|Height|Dimension of particle in Z plane|Micrometres|Double|No|
|Diameter|Widest dimension of particle|Micrometres|Double|No|
|Aspect|Ratio of width to height, basic measure of obliquity|None|Double|No|
|Area|Total detected area of particle|Micrometres|Double|No|
|Perimeter|Total length of particle edge|Micrometres|Double|No|
|Eccentricity|How elongated (oval-like) the particle is, as a fraction of unity (1 = fully elongated in one axis)|Percentage|Double|No|
|Circularity|How circular the particle is, as a fraction of unity (1 = circular)|Percentage|Double|No|
|Solidity|Calculated denseness based upon diffraction of light, as a fraction of unity (1 = solid)|Percentage|Double|No|
|Identification|Spectral library item name|None|Text|No|
|Notes|Free text entered by the operator|None|Text|Yes|
|Match|Identifies if it was performed by the system (Auto) or by the user (Manual)|None|Text|No|
|Quality|Relation of this particle spectra to the spectra library, as a fraction of unity (1 = perfect match to library)|None|Double|No|
