### Normally you shouldn't be using these, but for documentation's sake they're included here. 

```python
extract_zips(dir_string)
#Unneeded to use normally. 
#Creates two folders 'json_files' and 'pdb_files' and stores the .json and .pdb files from the folders inside.
#Parameter: a string (optional).

get_pae_files(dir_string)
#Reads all .json files from a folder (by default, 'json_files'). Assumes the .json files are those from the predictions.
#Parameter: a string (optional).
#Returns a dictionary.

get_plddt_files(dir_string)
#Reads all .pdb files from a folder (by default, 'pdb_files') and extracts the pLDDT values from its CA atoms.
#Parameter: a string (optional).
#Returns a dictionary.

pae_results(protein_1,protein_2)
#Compares the PAE values of two proteins by reading .json files and creating heatmaps. Protein_2 is optional.
#Admits both strings and entries from the get_pae_files() dictionary.
#Prints heatmaps.
```
![pae](https://user-images.githubusercontent.com/62774640/174699169-3e1f19b3-2ac4-41db-afed-71db8fd18c79.jpeg)

```python
plddt_results(protein_1,protein_2)
#Compares the pLDDT values of two proteins by reading .pdb files and plotting values of all CA atoms. Protein_2 is optional.
#Admits both strings and entries from the get_plddt_files() dictionary.
#Prints a plot.
```
![plddt](https://user-images.githubusercontent.com/62774640/174700466-921443d1-bee0-4a91-aa85-98b66b558242.jpeg)


```python
superimpose_proteins(protein_1,protein_2)
#Rotates and translates the molecular structure of protein_2 to superimpose (match) it with protein_1.
#Both proteins must be of the same length for it to work properly.
#Creates a .pdb file on the root folder named "superimposed_{filename}.pdb".
#Parameters: strings.
#Prints the mean RMSD.
#Returns the name of the new PDB file created.

calc_individual_rmsd(protein_1,protein_2,start,end)
#Calculates the individual RMSD (Root mean-square deviation) between CA atoms of both proteins.
#protein_1 and protein_2 must be strings. start and end must be positive int numbers and are optional.
#Plots the result and prints the mean RMSD.
#Returns a list with the values per CA pair.
```
