# test model and bSDD dictionaries

Data accompanying the paper submitted to ITcon (Journal of Information Technology in Construction) on the recognition of the items of a regional price list in IFC models through bSDD dictionaries. 

## Contents

- `model/Tutti_test.ifc`: test model (IFC4X3_ADD2) exported from Autodesk Revit 2026 with the modelling templates; the test elements are listed in Table A1 of the paper by their GlobalId.
- `dictionaries/`: bSDD dictionaries in the bSDD import format (JSON), in the versions used for the results of the paper.
  - `prezzario_2026.0.1_EN_*.json` and `prezzario_2026.0.1_IT_*.json`: items, products and modelling templates of the 2026 price list of the Veneto Region (VEN26), in English and in the Italian translation file.
  - `cpr-dt_0.3_*.json`: product properties of the harmonised standards (data templates under the Construction Products Regulation), related to the IFC 4.3 properties.
  - `dpp-demo_0.1_EN_*.json`: fictitious commercial products, created only to test the use of digital product passports; they do not describe real products.

## Licence

The contents of this repository are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0); see `LICENSE`.
