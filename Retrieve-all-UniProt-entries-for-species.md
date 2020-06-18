# Planning Python script to retrieval all cazyme entries for species from UniProt

**Script name:** get_species_uniprot  
**Aims:** Retrieve all cazyme entries from UniProt for a species, storing them within a dataframe.
**Data to retrieve from UniProt:**
- id
- entry name
- protein names
- length
- mass
- domains
- domain
- families
- go-id
- go(molecular function)
- go(biological process)
- sequence (Aa) - *can this be retrieved as a column? If not retrieve and add column to data-frame*

**Module:** This script will fit in the `genbank` module, although this module maybe renamed to `annotations` because this is the overall common aim of the scripts. Alternatively, the script will be part of a new module called `annotations`, which will include future scripts that deal with collating, filtering and/or processing the retrieved annotations.

## Script structure

### Imports

import pandas as pd

from pathlib import Path

from bioservices import UniProt

### Main

- Organise building of parser and logger, call function to retrieve input data-frame from `directory_handling` module of `pyrewton`
- Call function to call to orchestrate calling to UniProt, adding only data for proteins with CAZyDB link to a growing data-frame with a unique protein per row. - `get_protein_df()`

### get_protein_df()

- Function to orchestrate retrieval of only CAZyDB-linked proteins from UniProt for a specific species.
- Pass function the input data-frame, iterate over rows.
- Take the genus and species and pass to another function that calls to UniProt and retries all proteins associated from that species
- Receive data frame from calling the uniprot-calling function and add to a growing data-frame that will collate all proteins from all species

### get_uniprotkb_data()

- Call to UniProt and retrieve all protein data for specific species
- Remove proteins which do not have a link to CAZy, and potentially keep those that do not have a link to CAZy but have data indicating they are a cazyme (such as by EC number and/or GO function)
- Return dataframe containing all the proteins (a unique protein per row) to the `get_protein_df()` function.
