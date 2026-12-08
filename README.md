
# UK Biobank publications: A further analysis of publication acknowledgements and application IDs

## Background and aims

This repository contains the results of further analyses of two studies that assess the extent to which scientific publications based on UK Biobank (UKB) data cite a valid UKB application ID.

For both studies, I searched the UKB publications catalogue using the titles and DOIs of the papers assessed.
The aim was to identify a corresponding UKB publication ID and, where available, an associated application ID for each paper.

## Study 1: Maupin et al. (2025)

**Reference:** Maupin D, Spick M, Geifman N (2025).
Safeguarding Open Science from exploitative practices.
PLOS Medicine, 22(12): e1004851.
<https://doi.org/10.1371/journal.pmed.1004851>

In their paper *Safeguarding Open Science from exploitative practices* Maupin *et al*. conducted an audit of a sample of 321 open-access papers published between 2021 and 2025 that reference the use of UKB data.
The authors assessed whether these publications reported a valid UKB application number and whether the subject matter of each paper demonstrated hypothesis drift from the associated lay summary describing the project, as published on the UKB website.
Of the 321 papers assessed, 22 were found to have been published without stating a valid UKB application number.

A search of the UKB publications catalogue, conducted in April 2026 using the titles of the 22 papers identified as lacking a valid UKB application ID, identified a valid UKB publication ID for 20/22 of these papers (see: <https://pubpeer.com/publications/D9C93793DDEC93580D4950A57B3070>).
At the time of performing this search, the UKB catalogue did not publicly link publication IDs to their associated application IDs.

The UK Biobank has since updated its publicly accessible publications catalogue, available through both the UK Biobank Showcase and the UK Biobank website, so that application IDs are now linked to publication IDs.
In light of this update, I performed a search for all 321 publications included in the Maupin et al. study, using publication titles and DOIs to identify corresponding UKB publication IDs and associated application IDs.

### Results

The search identified the following:

- 314/321 publications had a UKB publication ID.

- 264/321 publications had both a publication ID and an associated application ID.

- Of the 7 publications without an identifiable UKB publication ID, one was a preprint of a publication that did have a corresponding publication ID.

- Of the 264 publications with both a publication ID and an application ID, 256 had an application ID matching the number identified in the original Maupin *et al.* study.

- Of the eight cases where the application IDs did not match:

  - One appeared to be a typographical error: the catalogue listed application ID 88159, whereas Maupin et al. reported 8159.

  - Two publications had application IDs identified in the UKB catalogue that had not been identified by Maupin *et al.* One of these was a conference abstract.

The results of this updated further analysis are available in: OSF-pilot-study-October2025_PreReg_Updated_Dec2026.csv

## Study 2: 5GH Foundation (2026) Reference: 5GH Foundation.

**Reference:** 53.7% UK Biobank Studies from China Do Not Disclose the Application IDs.
<https://web.archive.org/web/20261206185722/http://www.5gh.org.cn/Report/2026/000020.R2.html>

The 5GH Foundation conducted a similar analysis of publications to Maupin *et al*., 2025 reporting the use of UKB data.

5GH identified 14,993 publications using UKB data, of which 9,816 open-access articles were assessed through examination of their full text.
Their analysis found that around half (4,768/9,816) did not include a UKB application ID.

To conduct a further analysis, I took a random sample of 50 papers from the Supporting Information 2 file accompanying the 5GH Foundation report.
This file contained 2,100 open-access papers that did not disclose a UKB application ID and whose first authors were affiliated with Chinese institutions.

As with the analysis of Maupin *et al*., I searched the UKB publications catalogue using publication titles and DOIs to identify corresponding publication IDs and any associated application IDs.

### Results

The search identified the following:

- 16/50 publications had a corresponding UKB publication ID in the UKB publications catalogue.

- Of these 16 publications, only 8 also had an associated application ID.

- Of the 34 publications without an identifiable UKB publication ID, one was a poster presentation abstract.

- 30/34 publications without an identifiable publication ID were Mendelian randomisation studies.

- Overall, 33/50 publications in the sample involved Mendelian randomisation.

The high proportion of papers without UKB application Ids that are Mendelian randomisation studies is notable.
Studies of UKB data using this method, particularly two-sample Mendelian randomisation analyses, are renowned for being paper mill-esque publications that perform secondary analyses of published summary data.
As such it is likely that these publications did not directly analyse participant-level UKB data directly and as such did not require a UKB application.
It does however raise questions about research integrity and publication practices associated with ‘publish or perish’ culture.

The results of this further analysis are available in: 5GH_UKB_Supporting_Information_2_sample.csv

## Summary

The findings of the two studies further analysed here raise concerns about the transparency and traceability of scientific publications reporting the use of UK Biobank data, as well as the effectiveness of UKB's processes for monitoring publications arising from the data contributed by its circa half a million generous participants.

Due to breaches of sensitive participant-level UKB data, researchers have been unable to access UKB data for most of 2026 whilst a Secure Data Environment to control the output of data from its Research Analysis Platform (UKB-RAP) is put in place.
Prior to this UKB claim to have met the 'safe outputs' element of the 'Five Safes' framework by reviewing researchers publications (note that safe outputs usually refers to controlling the egress of data from secure platforms).
These studies therefore call into question the extent to which UKB have been monitoring publications that result from its data, and the extent to which unauthorised access to the data has occurred.

We should however be cautious and take the following into account:

- Secondary analysis of publicly available data: Some papers that reference using UK Biobank data will not have used participant-level data directly but rather performed secondary analysis of publicly available summary data.

- Publication reporting delays: For more recent papers, some authors may have submitted their publication information to UK Biobank but the information is not yet available in the public-facing publications catalogue.

- Failure to report publications or acknowledge UKB: Some papers may be part of a legitimatly-approved UK Biobank project but the authors overlooked informing UK Biobank about their publication and/or stating the application number within the acknowledgements section.
  However, the UKB Material Transfer Agreement (MTA) requires researchers to submit resulting publications to UKB and appropriately acknowledge the use of UKB data, including the relevant application number.

- Data incompleteness in the public UKB catalogue: The UKB website states that publications included in the publications catalogue on their website are "those publications resulting directly from UK Biobank approved projects".
  There are some papers in the UK Biobank publications catalogue with a publication number but no associated application number.
  Can we therefore to assume that these papers are the result of an approved application but that the information contained in publicly-accessible UK Biobank publications catalogue is incomplete.

- The issue is not geographically restricted: Failure to include a valid UKB application ID in a publication is not limited to researchers from a particular country or institution.

- Typographical errors and inconsistent reporting: Invalid application numbers reported in publications may sometimes result from typographical errors.
  In such cases, a valid application ID may still be identifiable by searching the UKB publications catalogue using the publication title or ID.

Overall, these analyses demonstrate that the absence of a valid UKB application ID in a publication does not necessarily mean that the research was conducted without appropriate approval or that researchers accessed participant-level data without authorisation.
Equally, the presence of a publication ID does not, in itself, establish that all relevant reporting and acknowledgement requirements have been met by researchers.

