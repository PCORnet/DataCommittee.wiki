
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
   - [https://github.com/ufbmi/pcornet_cdm](https://github.com/ufbmi/pcornet_cdm)
   - [CDM v3.0 errata at https://github.com/CDMFORUM/CDM-ERRATA](https://github.com/CDMFORUM/CDM-ERRATA)
   - [LHSNet at https://github.com/LHSNet/PCORNet-CDM](https://github.com/LHSNet/PCORNet-CDM)

 - on bitbucket
   - [gpcnetwork/gpc-pcornet-cdm](https://bitbucket.org/gpcnetwork/gpc-pcornet-cdm)


Related work:
 - [MCW_BMI/unstructured-notes-deidentification](https://bitbucket.org/MCW_BMI/unstructured-notes-deidentification)
 - [gpcnetwork/bc_qa](https://bitbucket.org/gpcnetwork/bc_qa/) - GPC Breast Cancer Data Quality Reporting
 - [https://datahandbook.epic.com/Reports/Details/9000400](https://datahandbook.epic.com/Reports/Details/9000400 ) University of Nebraska's suggestion on scripts posted on Epic's UserWeb for loading Epic Clarity data elements into i2b2
 - [portaquery](https://bitbucket.org/gpcnetwork/portaquery) -- migrate an query between i2b2 sites
 - [DECOY](https://github.com/PCORnet/DECOY) - Data Entrepreneur Clinical Observables Yardstick *toward a clinical equivalent to DeSYN PUF Files'' 

[Clinical Informatics Research Division](https://github.com/UTHSCSA-CIRD/) (GPC site at UT Health Science Center at San Antonio):
 - on github:
   - [Cohort characterization by finding over and under represented facts](https://github.com/UTHSCSA-CIRD/chinotype)
   - [Post-processing DataBuilder output to create a single, flat table representing visits as time-series-- i.e. one row per patient-date and one (or more) column/s per variable](https://github.com/UTHSCSA-CIRD/datafinisher)
   - [Various methods for finding a control cohort given a disease cohort](https://github.com/UTHSCSA-CIRD/Rcasematch)

 - [Semantic Processing of EHR data for Clinical Research](http://arxiv.org/abs/1511.03036). H. Sun, K. Depraetere, J. De Roo, G. Mels, B. De Vloed, M. Twagirumukiza, D. Colaert. Journal of Biomedical Informatics
   - "It is also possible to further convert data to application semantics and store the converted results in clinical research databases, e.g. i2b2, OMOP, to support different clinical research settings."
   - see also [SALUS](http://www.salusproject.eu/), Scalable, Standard based Interoperability Framework for Sustainable Proactive Post Market Safety Studies

### Analytics

### Crossover with CTSA

Note efforts toward [CIDR][] collaboration starting July 2012.

[CIDR]: http://clinfowiki.org/wiki/index.php/CIDR

## Misc (todo: organize)

  - [StoryTellingAndTestCases](https://informatics.gpcnetwork.org/trac/Project/wiki/StoryTellingAndTestCases)
*see also [ModelMashUp](https://informatics.gpcnetwork.org/trac/Project/wiki/ModelMashUp)*

  - liaisons?
    - NLM Value Set Authority Center?
      - UMLS?
    - CTSA, ACTS?
    - ODHSI?
  - architecture: OWL? schema.org?
    - relevant research: [Jos D. and co 2015 JBMI](http://www.j-biomed-inform.com/article/S1532-0464%2815%2900231-2/abstract)


## @@ call notes

@dckc, @rusincovitch, ...

 1. Intake - questions and requests (to the PCORnet data committee)
    - forums? a la OHDSI forums?
    - behond data committe: [CDM errata issue tracker](https://github.com/CDMFORUM/CDM-ERRATA/issues)
 2. Developer support - PCORnet developer community... ETL code... best in git; github is dominant open source community, but alternative such as gitlab, bitbucket can be ok, provided they are
    - public
      - password-protected stuff can be useful, though the friction
    - version history
    - issue tracking
 3. Document serving - "sharepoint like" - git is a distraction

"forums" and "forums"
PCORnet forums (periodic meetings)
  - CDM forum
    - [CDM forum interest groups](https://pcornet.imeetcentral.com/networkcollaboration/forum/4064165/)
  - DRN-OC forum
  - research and DRN forum
