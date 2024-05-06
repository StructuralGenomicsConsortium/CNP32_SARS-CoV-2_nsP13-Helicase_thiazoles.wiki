Helicase inhibitors as antiviral strategy:
DNA and RNA helicases are critical components of the viral replication-transcription complex. The discovery of Pritelivir demonstrated that inhibitors of the herpes simplex virus DNA helicase-primase could block the replication of strains that had developed resistance to the polymerase inhibitor acyclovir ([Birkmann et al., 2022](https://pubs.acs.org/doi/10.1021/acs.jmedchem.2c00668?ref=PDF)). SAR-CoV-2 RNA helicase (NSP13) catalyzes the separation of duplex oligonucleotides into single strands in a nucleotide triphosphate (NTP) hydrolysis-dependent manner. Due to high sequence conservation across the coronaviruses and its essential role in viral replication, NSP13 has been identified as an attractive drug target ([Yazdani et al., 2021](https://pubs.acs.org/doi/10.1021/acs.jproteome.1c00206)). [Newman et al.](https://doi.org/10.1038/s41467-021-25166-6) recently reported 65 fragment hits of NSP13 by crystal soaking, which identified several druggable pockets on the helicase.

DNA and RNA helicases contain two conserved RecA-like domains that have been shown to be druggable. Therefore, the synthesis of small arrays based on known chemotypes that target RecA-like domains is a targeted approach to developing new helicase inhibitors. The HSV DNA helicase and CoV RNA helicases belong to the same SF1 subfamily. This blog post describes our chemistry campaign around the sulfonamide chemotype that is found in the HSV DNA helicase inhibitor Pritelivir ([Kleymann, ACC 2004](https://doi.org/10.1177/095632020401500303)) (Fig 1). Although the crystal structure of Pritelivir with HSV helicase has not been solved yet, the allosteric binding site on the RecA domain has been identified by mutagenesis ([Birkmann et al., 2022](https://pubs.acs.org/doi/10.1021/acs.jmedchem.2c00668?ref=PDF)).

![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/aba47421-e306-4e02-b53e-03552ff88743)

Figure 1: HSV Helicase inhibitors ([Kleymann, 2004](https://doi.org/10.1177/095632020401500303))

Chemistry Campaign:
In the early 2000s, multiple laboratories reported the discovery of thiazoles and thiazolylamide chemotypes that were active against HSV in phenotypic assays. Optimization of these compounds into clinical candidates coincided with the identification of HSV helicase-primase as their molecular target (Fig 1). The binding site of Bay 57-1293 (Pritelivir) was identified by mutagenesis to lie on the interface of the two RecA-like domains. To design analogs of the core sulfonamide chemotype found in Pritelivir for screening on SF1 helicases, we deployed the following chemistry strategies:

A: Structural modification of Pritelivir
N-alkyl chain: N-alkyl substitution of Pritelivir was optimized from the early sulfonamide inhibitor for inhibition of HSV helicase. Therefore, we removed the alkyl substation at the 2-amine of thiazole to increase the increase the likelihood of cross-helicase activity.
The biphenyl moiety: Biphenyl moiety showed an increased potency for HSV helicase ([Kleymann, 2004](https://doi.org/10.2174/1568012043354242)). In our library, we avoided the incorporation of biphenyl-like substituents (Fig 2)
Thiazole sulfonamide: Thiazole sulfonamide and thiazoles were preferred chemotypes for HSV helicase inhibition. For the helicase-targeted array, five different 5-membered rings with diverse functional groups were synthesized.
B: Library synthesis consideration
Avoided lengthy multistep linear synthesis
Allowed mix and match of the thiazole and phenyl scaffolds
Used calculated physicochemical properties to target drug-like chemical space
Designed two initial 10 x 5 arrays for a total of 100 analogs
C: Data-driven further optimization
Screening against SARS-CoV-2 nsp13 helicase was performed by SPR and ATPase assays. Compounds were also assessed in a SARS-CoV-2 viral replication assay.

![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/7642fecb-dc65-45d1-bda7-b92f808a7ad2)

Figure 2. NSP13 chemistry campaign based on HSV helicase Pritelivir. R1 and R2 = Biphenyl for controlled analog; heteroaromatic, fused-ring system, phenyl, benzyl, substituted alkyl chain, etc.

General synthesis scheme:
Thiazole series contains two series of compounds, amide and urea. The following general schemes are used to access the designed library:


![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/f54b90e5-afa6-4456-9cb5-01faacb0ecfd)

Scheme 1: Synthesis of amide series using standard amide coupling from the commercial building blocks.

![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/4359f7e2-6e11-4418-a05e-2f6ece78f868)

Scheme 2: Synthesis of urea series using CDI or 4-nitrophenyl chloroformate to activate the amine in the presence of MDC, room temperature for 16 h, followed by adding amino thiazole in acetonitrile.

In-Vitro HTS screening:
To date, 40 new thiazole analogs were synthesized as outlined in Schemes 1 and 2. 25 of these analogs have been screened against SARS-CoV-2 nsp13 by in-vitro ATPase and SPR assays (Figures 3 to 5).

As expected, the HSV helicase inhibitor Pritelivir did not show any cross-activity in the NSP13 ATPase assay. However, in the preliminary ATPase assay, three of the sulfonamide analogs showed moderate activity ranging, with IC50s ranging between 8 to 57 μM.

![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/cf1d88d1-1091-4133-b1ea-0d7296a9f457)

Figure 3. NSP13 ATPase assay of Pritelivir and its representative analogs


![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/3644b73a-5606-4c18-8725-bb2f7474e2eb)

Figure 4. Representative structures and ATPase IC50 of selective scaffolds

Physicochemical Properties of synthesized analogs:
Aqueous solubility is one of the important drug properties of a tractable lead compound. Lipophilicity (cLogP) and melting point have been shown to be good predictors of aqueous solubility ([Tinworth et al. 2020](https://doi.org/10.1021/acs.jmedchem.9b01596)). The synthesized sulfinamide analogs have cLogP < 3 (Fig. 5), which is comparable to Pritelivir (cLogP = 2.78, MP °C = 177). All the labeled shapes in figure 5 showed some activity either in ATPase or SPR assay against NSP13. The top two compounds, RA-0001250-01 and RA-0001247-01 (ATPase IC50 8 µM and 17 µM, respectively), have cLogP of 1.82 and 0.93 and melting points of 176 °C and 175 °C, respectively. However, these two compounds were not active in the NSP13 SPR assay (Fig 6). At this stage, a secondary assay is required to confirm activity against NSP13 or SARS-CoV-2.


![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/014f23a1-0a74-404a-a962-61c78f1984be)

Figure 5. 2D representation of physicochemical properties and in-vitro activity profile of thiazole analogs. NSB = Non-saturable binding, NB = No binding, Sticky = Sticky property in SPR assay

![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/3489e387-fd5f-4678-ba1d-ea132ee67c63)

Figure 6. The SPR sensorgram of the top two thiazoles RA-0001250-01 and RA-0001247-01 and the experimental condition

### To date we synthesized more than 200 compounds from this series and tested in NSP13 helicase kinase glo assay, SPR, NSP13 helicase FRET unwindase assay, and cell-based antiviral assay

## Current Status:
Despite having some active hits in multiple assays we terminated this campaign due to the following reasons:
- Lack of clear SAR in multiple assays
- Lack of reproducibility
- Lack of in-vitro activity
- Solubility issues 

![image](https://github.com/StructuralGenomicsConsortium/CNP32_SARS-CoV-2_nsP13-Helicase_thiazoles/assets/108078845/1f84931d-7397-4599-be87-5ef8cdc8dc68)
