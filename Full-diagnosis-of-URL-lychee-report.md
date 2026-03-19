# Following contains full diagnosis of lychee url report. e.g. for what reason error occurred and what was the fix.

# T000_template/talktorial.ipynb
Works
---
https://github.com/volkamerlab/teachopencadd/blob/master/teachopencadd/talktorials/T002_compound_adme/talktorial.ipynb

https://github.com/volkamerlab/teachopencadd/issues/41/

---
Takes time and human verification needed
---
* [403] <https://academic.oup.com/nar/article/43/W1/W612/2467881> | Rejected status code: 403 Forbidden (configurable with "accept" option)

The '/' doesn't exist in the notebut but fails in Lychee!
---

* [404] <https://numpydoc.readthedocs.io/en/latest/format.html/> | Rejected status code: 404 Not Found (configurable with "accept" option)

* [404] <https://ipywidgets.readthedocs.io/en/stable/user_install.html/n> | Rejected status code: 404 Not Found (configurable with "accept" option)
* [400] <https://raw.githubusercontent.com/volkamerlab/teachopencadd/sepenv/downloader.py/> | Rejected status code: 400 Bad Request (configurable with "accept" option)


# T001_query_chembl/talktorial.ipynb
Human verification
---

* [403] <https://academic.oup.com/nar/article/43/W1/W612/2467881> | Rejected status code: 403 Forbidden (configurable with "accept" option)

The back-slash is not in .ipynb but exist in .json format!
---

* [400] <https://raw.githubusercontent.com/volkamerlab/teachopencadd/sepenv/downloader.py/> | Rejected status code: 400 Bad Request (configurable with "accept" option)


# T002_compound_adme/talktorial.ipynb
The back-slash is not in .ipynb but exist in .json format!
---
* [400] <https://raw.githubusercontent.com/volkamerlab/teachopencadd/sepenv/downloader.py/> | Rejected status code: 400 Bad Request (configurable with "accept" option)


# T003_compound_unwanted_substructures/talktorial.ipynb
Works
---

https://github.com/sriniker/TDT-tutorial-2014/blob/master/TDT_challenge_tutorial.ipynb

Human verification
---

* [403] <https://onlinelibrary.wiley.com/doi/full/10.1002/cmdc.200700139> | Rejected status code: 403 Forbidden (configurable with "accept" option)

* [403] <https://pubs.acs.org/doi/10.1021/acschembio.7b00903> | Rejected status code: 403 Forbidden (configurable with "accept" option)
* [403] <https://pubs.acs.org/doi/abs/10.1021/jm901137j> | Rejected status code: 403 Forbidden (configurable with "accept" option)

Back slash not in code!
---
* [400] <https://raw.githubusercontent.com/volkamerlab/teachopencadd/sepenv/downloader.py/> | Rejected status code: 400 Bad Request (configurable with "accept" option)

# T004_compound_similarity/talktorial.ipynb
Takes time and human verification needed
---
* [403] <https://onlinelibrary.wiley.com/doi/10.1002/9783527806539.ch6h> | Rejected status code: 403 Forbidden (configurable with "accept" option)
* [403] <https://pubs.acs.org/doi/abs/10.1021/ci100050t> | Rejected status code: 403 Forbidden (configurable with "accept" option)

# T005_compound_clustering/talktorial.ipynb
Human verification needed
---
* [403] <https://pubs.acs.org/doi/abs/10.1021/ci9803381> | Rejected status code: 403 Forbidden (configurable with "accept" option)

# T006_compound_maximum_common_substructures/talktorial.ipynb
Back-slash is not in code
---
* [404] <https://gist.github.com/greglandrum/82d9a86acb3b00d3bb1df502779a5810/n> | Rejected status code: 404 Not Found (configurable with "accept" option)

### T007_compound_activity_machine_learning/talktorial.ipynb
Works
---
* [403] <https://doi.org/10.1021/acs.jmedchem.6b01611> | Rejected status code: 403 Forbidden (configurable with "accept" option)
* [403] <https://doi.org/10.1021/ci100050t> | Rejected status code: 403 Forbidden (configurable with "accept" option)
* https://github.com/Team-SKI/Publications/blob/master/Profiling_prediction_of_kinase_inhibitors/Build_ABL1_model.ipynb
* https://github.com/Team-SKI/Publications/tree/master/Profiling_prediction_of_kinase_inhibitors


### T008_query_pdb/talktorial.ipynb

Fixed
---
* [404] <https://pdb101.rcsb.org/learn/guide-to-understanding-pdb-data/beginner%E2%80%99s-guide-to-pdb-structures-and-the-pdbx-mmcif-format> | Rejected status code: 404 Not Found (configurable with "accept" option)

4 is removed from url
* https://www4.rcsb.org/news?year=2020&article=5eb18ccfd62245129947212a&feature=true

Works
---
* [403] <https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/btv543> | Rejected status code: 403 Forbidden (configurable with "accept" option)
* https://github.com/williamgilpin/pypdb/blob/master/demos/demos.ipynb


Works (following are in code cell)
---
* [400] <https://data.rcsb.org/graphql?query={query}\> | Rejected status code: 400 Bad Request (configurable with "accept" option)
* [404] <https://data.rcsb.org/rest/v1/core/chemcomp/%7Bligand_id.upper()%7D/> | Rejected status code: 404 Not Found (configurable with "accept" option)

# T009_compound_ensemble_pharmacophores/talktorial.ipynb
Works
---
* https://github.com/rdkit/UGM_2016/blob/master/Notebooks/Stiefl_RDKitPh4FullPublication.ipyn

# T010_binding_site_comparison/talktorial.ipynb
Works
---
* https://www.eurekaselect.com/67606/article/how-measure-similarity-between-protein-ligand-binding-sites

# T011_query_online_api_webservices/talktorial.ipynb

As expected in code
---
* [ERROR] <https://api.webservice.com/some/endpoint?parameter1=value1&parameter2=value2\n>
* https://raw.githubusercontent.com/openkinome/kinodata/master/data/KinHubKinaseList.csv/
* https://raw.githubusercontent.com/openkinome/kinodata/master/data/KinHubKinaseList.txt>
* https://static.hotjar.com/c/hotjar

Works
---
* https://en.wikipedia.org/wiki/Proteinogenic_amino_acid/
* https://github.com/openkinome/kinodata/blob/master/data/KinHubKinaseList.csv
* https://github.com/openkinome/kinodata/blob/master/data/KinHubKinaseList.csv
* https://klifs.net/api/kinase_families
* https://klifs.net/api/kinase_families?kinase_group=TK
* https://klifs.net/api/kinase_groups/
* https://klifs.net/api/kinase_information/

Code output
---
* https://klifs.net/api

# T012_query_klifs/talktorial.ipynb
Works
---
* https://klifs.net/api/bioactivity_list_pdb?ligand_PDB=IRE
* https://klifs.net/swagger/swagger.json