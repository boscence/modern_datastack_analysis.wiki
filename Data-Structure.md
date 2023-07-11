The data is stored in the following directory structure.

data: the parent data folder.
mds: A folder indicating that all data under here is from mds (moderndatastack.xyz).
source: the raw jsons taken from the website.
staging: parquets from simple transformation applied to the source jsons.

```
moder_datastack_analysis
└───data
│   └───source
│       └───mds
│       │   source_mds_20230711__1mg.json
│       │   ...
│   └───staging
│       └───mds
│           └───company
│           │   stg_mds_20230711__source_mds_20230711__1mg_company.parquet.gzip
│           │   ...
│           └───stack
│           │   stg_mds_20230711__source_mds_20230711__1mg_stack.parquet.gzip
│           │   ...
```