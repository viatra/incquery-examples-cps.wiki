## Scenario based performance evaluation

### LowSynch Scenario

### SimpleScaling Scenario

### Client-Server Scenario

### Publish-Subscribe Scenario

## Generator performance

Performance of the [[Generator|Model-Generator]] can be tested with predefined scenarios. Scenarios define scalable `ICPSConstraints`. The output of the generator is depending on the input of the scenario (scale).

### Client-Server Scenario

| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |    196   |     329     |           5          |
|   8   |    976   |     1679    |          10          |
|   16  |   1876   |     3239    |          17          |
|   32  |   3646   |     6299    |          32          |
|   64  |   7196   |    12439    |          62          |
|  128  |   14266  |    24659    |          151         |
|  256  |   28396  |    49079    |          348         |
|  512  |   56616  |    97839    |         1836         |
|  1024 |  113036  |    195319   |         3088         |

### Publish-Subscribe Scenario

| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |    196   |     329     |           4          |
|   8   |    976   |     1679    |           9          |
|   16  |   1876   |     3239    |          15          |
|   32  |   3646   |     6299    |          27          |
|   64  |   7196   |    12439    |          61          |
|  128  |   14266  |    24659    |          140         |
|  256  |   28396  |    49079    |          323         |
|  512  |   56616  |    97839    |         1144         |
|  1024 |  113036  |    195319   |         4231         |


### LowSynch Scenario

| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |   2401   |     4042    |          659         |
|   8   |   21193  |    35580    |          627         |
|   16  |   37638  |    62993    |          411         |
|   32  |   85406  |    143807   |          788         |
|   64  |  150915  |    253494   |         1152         |
|  128  |  340656  |    574093   |         2701         |
|  256  |  606887  |   1025244   |         5502         |
|  512  |  1253827 |   2122556   |         15044        |
|  1024 |  2434477 |   4157629   |         37956        |

### SimpleScaling Scenario

| Scale | EObjects | EReferences | Generating Time (ms) |
|-------|----------|-------------|----------------------|
|   1   |    680   |     1196    |           9          |
|   8   |   5481   |    10094    |          39          |
|   16  |   9609   |    17773    |          66          |
|   32  |   22151  |    40538    |          161         |
|   64  |   39227  |    72476    |          287         |
|  128  |   88698  |    163228   |         1772         |
|  256  |  158506  |    290397   |         1990         |
|  512  |  327234  |    600214   |         3459         |
|  1024 |  642467  |   1171992   |         11969        |

## M2M Transformation performance