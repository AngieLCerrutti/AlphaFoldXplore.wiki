# Welcome to the AlphaFoldXplore wiki!

### Functions

```python
set_up()
#Downloads and installs AlphaFold.

predict(dir_string)
#Does not work without running set_up() beforehand.
#Predicts the terciary structure of a single protein (or a group of them) by reading a FASTA file.
#Simplified to default parameters to speed up the process. 
#Returns a dictionary with the predicted results inside in form of objects. (how to use them is pending)


```python
#As for the predicted methods object, its methods are:

plot_pae(optional_object_for_comparison)

plot_plddt(optional_object_for_comparison)

fit(sample_object)

rmsd(sample_object,start,end)

view(optional_object_for_comparison)
```
![rmsd](https://user-images.githubusercontent.com/62774640/174699787-d526c0d6-26d7-4ec4-93a2-d0762e1af301.jpeg)

## Documentation

AlphaFoldXplore can be ran infinitely, or rather, as long as Collab allows you to do so uninterrupted. Hence the usefulness in dropping a long multiFASTA file for it to do its work.

Please note that AlphaFoldXplore will only predict properly sequences of up to 650 residues on a free Colab machine. Using longer sequences with those resources is very likely to crash your session (and for now, lose all your results).
