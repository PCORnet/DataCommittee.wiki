## CDM forum
  - [PCORnet CDM](http://www.pcornet.org/pcornet-common-data-model/)
  - [CDMFORUM](https://github.com/CDMFORUM/CDM-ERRATA) PCORNet CDM forum github organization
    - [CDM-ERRATA](https://github.com/CDMFORUM/CDM-ERRATA) PCORNet CDM v3.0 errata
  - [CDM forum interest groups](https://pcornet.imeetcentral.com/networkcollaboration/forum/4064165/) on imeet central

### Data Infrastructure Collaborative Development by PCORNet CDRN / PPRN

(for reference: [pcornet CDRNs](http://pcornet.org/clinical-data-research-networks/), [pcornet PPRNs](http://pcornet.org/patient-powered-research-networks/))

 - ADVANCE / OCHIN
 - CAPriCORN / Northwestern
 - GPC / KUMC
   - [kumc-bmi/i2p-transform](https://github.com/kumc-bmi/i2p-transform)
     - forked from [SCILHS/i2p-transform](https://github.com/SCILHS/i2p-transform)
     - earlier work: [gpcnetwork/gpc-pcornet-cdm](https://bitbucket.org/gpcnetwork/gpc-pcornet-cdm) (on bitbucket)
     - supporting tool:
       - [portaquery](https://bitbucket.org/gpcnetwork/portaquery) -- migrate an query between i2b2 sites
   - MCW
     - [MCW_BMI/unstructured-notes-deidentification](https://bitbucket.org/MCW_BMI/unstructured-notes-deidentification)
   - UNMC
     - [Epic UserWeb Reports 9000400](https://datahandbook.epic.com/Reports/Details/9000400 ) University of Nebraska's suggestion on scripts for loading Epic Clarity data elements into i2b2
 - PORTAL / Kaiser
 - REACHnet
 - Mid-South CDRN / Vanderbilt University
 - PEDSnet / CHOP
   - [PEDSnet/pedsnetcdm_to_pcornetcdm](https://github.com/PEDSnet/pedsnetcdm_to_pcornetcdm)
   - [https://github.com/chop-dbhi/ ](https://github.com/chop-dbhi/) and more specifically
     - [https://github.com/chop-dbhi/data-models-sqlalchemy](https://github.com/chop-dbhi/data-models-sqlalchemy)
   - [OHDSI/OMOPV4_PCORNetV1_ETL](https://github.com/OHDSI/OMOPV4_PCORNetV1_ETL)
 - NYC-CDRN / Cornell
 - OneFlorida / University of Florida
   - [ufbmi/pcornet_cdm](https://github.com/ufbmi/pcornet_cdm)
 - LHSNet / Mayo Clinic
   - [LHSNet/PCORNet-CDM](https://github.com/LHSNet/PCORNet-CDM)
 - pSCANNER / UCSD
 - PaTH / Pittsburgh
   - [dbmi-pitt](https://github.com/dbmi-pitt) github org
 - SCILHS / Harvard
     - [SCILHS/i2p-transform](https://github.com/SCILHS/i2p-transform)
       - [SCILHS i2b2 PCORnet Common Data Model Ontology](https://community.i2b2.org/wiki/display/SCILHS/SCILHS+i2b2+PCORnet+Common+Data+Model+Ontology+Home)
 - PMS_DN
   - [to-PCORNET-CDM](https://github.com/hms-dbmi/i2b2-to-PCORNET-CDM)
 - SEDI
   - [AppInformatics/SEDI_to_PCORnetCDM](https://github.com/AppInformatics/SEDI_to_PCORnetCDM)

## Related work

 - [Semantic Processing of EHR data for Clinical Research](http://arxiv.org/abs/1511.03036). H. Sun, K. Depraetere, J. De Roo, G. Mels, B. De Vloed, M. Twagirumukiza, D. Colaert. Journal of Biomedical Informatics
   - "It is also possible to further convert data to application semantics and store the converted results in clinical research databases, e.g. i2b2, OMOP, to support different clinical research settings."
   - see also [SALUS](http://www.salusproject.eu/), Scalable, Standard based Interoperability Framework for Sustainable Proactive Post Market Safety Studies

## Analytics

 - GPC
   - [kumc-bmi/bc_qa](https://github.com/kumc-bmi/bc_qa) - GPC Breast Cancer Data Quality Reporting
   - [UTHSCSA-CIRD](https://github.com/UTHSCSA-CIRD/)
     - [chinotype](https://github.com/UTHSCSA-CIRD/chinotype) - Cohort characterization by finding over and under represented facts
     - [datafinisher](https://github.com/UTHSCSA-CIRD/datafinisher) - Post-processing DataBuilder output to create a single, flat table representing visits as time-series-- i.e. one row per patient-date and one (or more) column/s per variable
     - [Rcasematch](https://github.com/UTHSCSA-CIRD/Rcasematch) - Various methods for finding a control cohort given a disease cohort

## Synthetic data lab

 - [DECOY](https://github.com/PCORnet/DECOY) - Data Entrepreneur Clinical Observables Yardstick *toward a clinical equivalent to DeSYN PUF Files'' 

## Crossover with CTSA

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


### @@ call notes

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

  - DRN-OC forum
  - research and DRN forum
