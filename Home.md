# Welcome to the AlphaFoldXplore wiki!

## Functions
### Base
```python
**set_up()**
#Downloads and installs AlphaFold. This is mandatory to run before using the predict() function; otherwise you will get an exception.
#The download is about 4GB size. Takes about a minute on a Colab machine.

**predict(dir_string)**
#Does not work without running set_up() beforehand.
#Predicts the terciary structure of a single protein (or a group of them) by reading a FASTA file.
#Simplified to default parameters to speed up the process. 
_#Parameter:_ a string to the file.
_#Returns:_ a dictionary with the predicted results inside in form of Prediction_results-type objects.
#Keys are named from 'p1' to the amount of proteins predicted in a run, up to 'pn' with n proteins.
#Along with the dictionary, it also downloads several .ZIP files to both your Colab machine and your actual machine if allowed. 
#Each ZIP file is named with a protein from the original FASTA file, and inside it contains a .json file and a .pdb file. 
#The .json file may only be used for PAE result exploring, where as the .pdb file allows you to explore the properties of the protein and show it.
#Additionally, it downloads an .afxt file, which is a simple text file containing the names of the .zip files created from the predictions. 
#This file can be used to load up the results on a different session.

**load(dir_string)**
#Reads an .afxt file and its related .zip folders to grab the results.
#Please keep the .zip file on the same folder as the AlphaFoldXplore Python file.
_#Parameter:_ a string to the .afxtfile.
_#Returns:_ a dictionary with the predicted results inside in form of Prediction_results-type objects.

run()
#Searchs for files on the "input" folder first, and then the main folder if failed. Depending on the first file read, either load() or predict() will run.
_#Returns:_ a dictionary with the predicted results inside in form of Prediction_results-type objects.
```

### Prediction_results

This object is given as the returned value of the ```predict()``` or ```run()``` function, and it initially is present inside a dictionary, but it can be safely assigned to other variable.

It contains information about the prediction of an individual protein. Contains as properties (in parenthesis the actual name they have):
* The name of the protein (name);
* The directory the result is actually stored on (directory);
* The time AlphaFoldXplore spent predicting its structure (time);
* Information about the machine used to predict (machine_details).

With that in mind, this is the object you'd ideally want to be doing your result exploring on.  
You would call an object of this type with ```object_name.method()``` or ```object_name.property```.
Its methods are:
```python

plot_pae(optional_object_for_comparison, substract=False)
#Takes the PAE values of the protein (and another one optionally) by reading .json files and plotting heatmaps.
#Parameters: another optional Prediction_results object, and an optional boolean for whether you want to substract both plots or not (will return a single plot with the difference) that defaults to False.
#Returns: printed heatmaps.
```
![pae](https://user-images.githubusercontent.com/62774640/174699169-3e1f19b3-2ac4-41db-afed-71db8fd18c79.jpeg)

```python
plot_plddt(optional_object_for_comparison)
#Plots the pLDDT values of the protein (and an additional one for comparison) per AA by reading .pdb files and plotting values of all CA atoms.
#Parameters: an optional Prediction_results object.
#Returns: a printed plot.

fit(sample_object)
#Rotates and translates the molecular structure of the sample protein to superimpose (match) it with the protein the method was called on.
#Both proteins must be of the same length for it to work properly.
#Parameters: a Prediction_results object.
#Prints the mean RMSD.
#Returns: a new Prediction_results object with the superimposed protein.
#Also creates a .zip file on the root folder named "superimposed_{sample_object.name}.zip", that the new object references to.

rmsd(sample_object,start,end)
#Calculates the individual RMSD (Root mean-square deviation) between CA atoms of both proteins.
#Parameters: a Prediction_results object and two optional positive int numbers indicating the start and the end positions of the RMSD calculation.
#Plots the result and prints the mean RMSD.
#Returns: a list with the values per CA pair.
```
![rmsd](https://user-images.githubusercontent.com/62774640/174699787-d526c0d6-26d7-4ec4-93a2-d0762e1af301.jpeg)

```python
view(optional_object_for_comparison)
#Shows the terciary structure of the protein (and an additional one for comparison) visually. The visual result is interactive.
#This command does not work on Colab due to widget limitations. Attempting to run it there will throw an exception.
#Parameters: another optional Prediction_results object.
#Returns: a NGLView object, that would instantly show the protein if not assigned to a variable.
```


## Documentation

AlphaFoldXplore can be ran infinitely, or rather, as long as Collab allows you to do so uninterrupted (which usually is about two to three hours in free plans). Hence the usefulness in dropping a long multiFASTA file for it to do its work.

Please note that AlphaFoldXplore will only predict properly sequences of up to 650 residues on a free Colab machine. Using longer sequences with those resources is very likely to crash your session (and for now, lose all your results).
