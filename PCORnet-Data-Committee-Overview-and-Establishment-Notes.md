Outlined by Russ Waitman, Data Committee Chair

Entering phase 2 of funding, PCORnet has established a [Governance Structure](http://pcornet.org/about-pcornet/how-pcornet-is-organized/) that includes 3 main committees: Data, Research, and Engagement for the network.  

"The Data Committee oversees PCORnet’s data network, advancing informatics and research data innovations that support PCORnet’s goals."

PCORnet's website contains further details on [Governance Policies](http://pcornet.org/wp-content/uploads/2015/12/PCORnet-Governance-Policies-final.pdf) and the descriptions provided to the committee chairs were provided by PCORI on November 14, 2015:
- [[Description of the PCORnet Committees]]
- [[Overview of Committee Chair Roles and Responsibilities]]
- [[Overview of PCORnet Committee Composition]]
- [[Descriptions of the PCORnet Committee Chair Positions]]

### Initial tasks
In reviewing our guidance, my assessment, the RAND PCORnet evaluation report, and further instruction of PCORI:

- Select two patient committee members as we didn't receive any on initial nomination process.  

- Develop a Living Committee Charter and Data Infrastructure Oversight Process in coordination with the other Committees and Coordinating Center that:
  - Establishes a meeting schedule 
  - Develops an email distribution list and public internet forums
  - Creates workgroups when necessary 
  - Works with other committees to identify cross cutting topics and delineate responsibilities
  - Defines Specific Aims, Objectives, Milestones and Metrics 

- Assess current Data Strategy Implementation
  - Timeline for Development and Deployment of the Distributed Research Network (DRN) component
  - Timeliness, affordability, scalability at Operation

- Establish Data Governance and Institutional Agreements to enable all the Use Cases needed for PCORnet to maximize sustainability and advance comparative effectiveness research
  - DRN operation
  - PPRN <-> CDRN exchange
  - Shipping Data

- Adjust development methodology

- Foster Data **Community** via PCORnet
  - Determine placement and participation of PCORnet data infrastructure in larger context and communities
  - NIH/NCATS/CTSA
  - Surveillance: OMOP IMEDS Sentinel
- Establish Data Governance to enable PCORnet to meet the varied uses required by members and pending protocols.  

- Information Security

- Interventional Informatics and Data Collection 



Other activities may include:
- Identify high priority data domains for inclusion in the data network
- Develop and propose annual updates of the Common Data Model
- Develop and propose optional modules to the Common Data Model
- Monitor data quality of the DRN (will require regular reporting from the CC)
- Monitor the use of the PopMedNet Query Tool in collaboration with the CC
- Develop and oversee processes for requesting access to the DRN query tool in collaboration with the CC


The [GPC wiki DataCommittee topic](https://informatics.gpcnetwork.org/trac/Project/wiki/DataCommittee) has some earlier thoughts.


### Data Governance thoughts

 - [GPC ticket #26](https://informatics.gpcnetwork.org/trac/Project/ticket/26) - de-identification of dates in GPC shared datasets: date shifting? by how much?


### Code contribution

Repositories related to the [PCORnet CDM](http://www.pcornet.org/pcornet-common-data-model/):
 - on github:
   - [hms-dbmi/i2b2-to-PCORNET-CDM](https://github.com/hms-dbmi/i2b2-to-PCORNET-CDM)
     - not to be confused with [SCILHS i2b2 PCORnet Common Data Model Ontology](https://community.i2b2.org/wiki/display/SCILHS/SCILHS+i2b2+PCORnet+Common+Data+Model+Ontology+Home)
   - [OHDSI/OMOPV4_PCORNetV1_ETL](https://github.com/OHDSI/OMOPV4_PCORNetV1_ETL)
   - [AppInformatics/SEDI_to_PCORnetCDM](https://github.com/AppInformatics/SEDI_to_PCORnetCDM)
   - [PEDSnet/pedsnetcdm_to_pcornetcdm](https://github.com/PEDSnet/pedsnetcdm_to_pcornetcdm)
   - [https://github.com/chop-dbhi/ ](https://github.com/chop-dbhi/) and more specifically
   - [https://github.com/chop-dbhi/data-models-sqlalchemy](https://github.com/chop-dbhi/data-models-sqlalchemy)


 - on bitbucket
   - [gpcnetwork/gpc-pcornet-cdm](https://bitbucket.org/gpcnetwork/gpc-pcornet-cdm)


Related work:
 - [MCW_BMI/unstructured-notes-deidentification](https://bitbucket.org/MCW_BMI/unstructured-notes-deidentification)
 - [gpcnetwork/bc_qa](https://bitbucket.org/gpcnetwork/bc_qa/) - GPC Breast Cancer Data Quality Reporting
 - [portaquery](https://bitbucket.org/gpcnetwork/portaquery) -- migrate an query between i2b2 sites
 - [DECOY](https://github.com/PCORnet/DECOY) - Data Entrepreneur Clinical Observables Yardstick *toward a clinical equivalent to DeSYN PUF Files'' 

[Clinical Informatics Research Division](https://github.com/UTHSCSA-CIRD/) (GPC site at UT Health Science Center at San Antonio):
 - on github:
   - [Cohort characterization by finding over and under represented facts](https://github.com/UTHSCSA-CIRD/chinotype)
   - [Post-processing DataBuilder output to create a single, flat table representing visits as time-series-- i.e. one row per patient-date and one (or more) column/s per variable](https://github.com/UTHSCSA-CIRD/datafinisher)
   - [Various methods for finding a control cohort given a disease cohort](https://github.com/UTHSCSA-CIRD/Rcasematch)

### Analytics

## #Crossover with CTSA

Note efforts toward [CIDR][] collaboration starting July 2012.

[CIDR]: http://clinfowiki.org/wiki/index.php/CIDR

[[ConcordanceTerms]]?
