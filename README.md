# Project-DataWithBara
Project create Datawarehouse from channel DataWithBara using DBT and Postgresql

**Structure Folder:**
<pre>
Project-DataWithBara/
├── analytics
│   ├── dbt_withbara
│   │   ├── analyses
│   │   ├── dbt_internal_packages
│   │   ├── dbt_project.yml
│   │   ├── macros
│   │   ├── models
│   │   │   └── example
│   │   ├── README.md
│   │   ├── seeds
│   │   │   ├── seeds.yml
│   │   │   ├── source_crm
│   │   │   │   ├── cust_info.csv
│   │   │   │   ├── prd_info.csv
│   │   │   │   └── sales_details.csv
│   │   │   └── source_erp
│   │   │       ├── CUST_AZ12.csv
│   │   │       ├── LOC_A101.csv
│   │   │       └── PX_CAT_G1V2.csv
│   │   ├── snapshots
│   │   ├── target
│   │   └── tests
│   └── logs
├── assets
│   └── bronze_layer.jpg
├── dataset
│   ├── source_crm
│   │   ├── cust_info.csv
│   │   ├── prd_info.csv
│   │   └── sales_details.csv
│   └── source_erp
│       ├── CUST_AZ12.csv
│       ├── LOC_A101.csv
│       └── PX_CAT_G1V2.csv
├── LICENSE
└── README.md
</pre>

**Diagram Flow**

Insert from raw CSV to Postgres using `Seeds` from DBT. Datatype defined on `dbt_project.yml` for each CSV. Table name formated with convention name given prefix on header based on the folder.

Insert CSV to Bronze Layer

![Bronze Layer Diagram](assets/bronze_layer.jpg)
