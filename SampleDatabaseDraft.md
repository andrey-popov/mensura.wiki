# Draft format for sample database

As outlined in [issue #26](https://github.com/andrey-popov/mensura/issues/26), it would be convenient to describe properties of samples in a text file rather than specifying them in code every time.
This page collects details for the issue.


## Possible format

Possible entry for a single sample:

```json
[
  {
    "datasetId": "ttbar-pw_3.1.0_wdo",
    "files": [
      "ttbar-pw_3.1.0_wdo_p*.root"
    ],
    "isData": false,
    "process": [
      "tt", "tt inclusive"
    ],
    "physicsId": "20ebd9ae4c791b9f98d45cadb018ae0d",
    "crossSection": 831.76,
    "eventsProcessed": 97994442,
    "meanWeight": 1,
    "meanLHEWeights": [
      {
        "index": 0,
        "value": 1
      },
      {
        "index": 4,
        "value": 0.8726374369
      },
      {
        "index": 8,
        "value": 1.140540765
      }
    ],
    "generator": [
      "POWHEG",
      "Pythia 8"
    ]
  }
]
```

Here `datasetId` is an arbitrary label that uniquely identifies an input dataset.
It will be returned by method `Dataset::GetSourceDatasetID`.
If several extended datasets with precisely the same physics content have been processed, they should receive different values of `datasetId` but identical `physicsId` (can be any unique string, say hash of the first part of the DAS name of the dataset).
Names of files can be listed explicitly, or a mask can be specified.
Description of simulated process in field `process` and names of generators used (`generator`) are arbitrary strings.
Majority of parameters apart from `datasetId` and `files` are optional and should have meaningful or not so meaningful defaults.


## Implementation

Not sure if there are suitable JSON or YAML parsers.
But there is no need for a generic parser since the format is restricted: the top-level data structure is always a list of samples, all possible fields in a sample are known in advance, and the nesting depth is very small.
Most properties of a sample are either scalars or lists of scalars.
The only exception to this is mean LHE weights, which should anyway be treated specially because they must be parsed into `std::map<unsigned, double>`.