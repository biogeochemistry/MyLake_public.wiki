# Adding New Chemical Species to MyLake
The following document shows the necessary steps required to add a chemical species to the MyLake model. This will be demonstrated through the addition of Fe to the model. The following steps apply to the MyLake V1.2 model currently available on the Biogeochemical Modelling Collaboration as of September 2015, and can be found through the GitHub page: [https://github.com/biogeochemistry](https://github.com/biogeochemistry) under the repository MyLake_public. The final version of the MyLake model after the addition can be found on the same page under the repository MyLake_BN_Test.

---

## Adjusting Example Initialization Files

The first step requires the addition of the desired species to the initialization files. These three files can be found within the program which utilizes the species (from this point assumed as iron/Fe). In the context of the MyLake_public repository, this contains the following three files within the Vansjo_application folder: 
1.	VAN_init_v12.xlsx
2.	VAN_input_PGS84_00_v12.xlsx
3.	VAN_para_v12.xlsx
![Example File Location](http://i.imgur.com/t7PyRNH.png)
Within these files, add an entry for the new species in a logical location such that its format matches that of similar entries:
![Example Excel File Prior to Iron Addition](http://i.imgur.com/P2GWITT.png)
will become
![Cells After the Addition of Iron Column](http://i.imgur.com/G36Gcmk.png)
These files all contain different information about the chemical you wish to add. Thus, we will go over each file to state exactly what you must add.

---

### VAN_init_v12.xls
This file contains the initial concentrations of each chemical species separated by depth in units of mg/m3. The depth ‘slice’ can be seen in the first column under the header **Z (m)**. There are two already established naming conventions within this file. Firstly, if an element is dissolved, simply type the name of the element followed by “z”. For example, to add dissolved iron, we could write **Fez (mg/m3)**. Likewise, if the chemical species is a sediment, it follows the same naming pattern as above, but is appended by “_sed”. Thus, iron sediment can be written as **Fez_sed (mg/m3)**.
To add the desired species to the initialization file, insert a full column using Excel, shifting all other column information forward. One can then populate the desired data underneath the newly named column header. This data must be in the units of mg/m3 to assist with consistency, as well as ease with the modification of the code base. Remember where in the list the new species is added in relation to other species. This will allow the files to remain consistent.

### VAN_input_PGS84_00_v12.xls
This file contains three main groups of information. It is important to note that instead of depth dependant, this file is time dependant. The first three columns contain the date information, and columns 4-10 contain weather and external condition information. The columns which follow represent the inflow data, once again measured in mg/m3. The naming convention is “Inflow_” followed by the chemical name. As such, iron would be written as **Inflow_Fe (mg/m3)**.
Once again, to add the species to the inflow file, insert a column using Excel. If possible, add the column to a position which corresponds to the first file that was modified. For example, in the first model, the iron column was added between the columns Chla, and DOC. In the current file, the inflow data was added between **Inflow_Chla** and **Inflow_DOC**. This data must be in the units of mg/m3 to assist with consistency, as well as ease with the modification of the code base. Remember where in the list the new species is added in relation to other species. This will allow the files to remain consistent.

### VAN_para_v12
This file contains a long list of physical parameters, inflow scaling parameters, and biological parameters. For the purposes of adding a new species, the only adjustment to be made is the addition of inflow scaling parameters. These care values which are multiplied by the inflow added by the previous files. In most cases, these can be left as 1. These values are unitless, and the row labels follow the structure “I_sc” followed by the chemical species. For iron, this is **I_scFe**.
To add the species to the parameter file, insert a row in Excel in the same relative position to the other chemicals used thus far. For iron, it is once again located between Chl and DOC. Add the name of the chemical to the Parameter column, followed by the scaling factor in the Value column. If the scaling value was 1, set Min and Max to “NaN” to inform the program that it will not perform a simulation between two values. If the value is less than one, these values can be set as desired. The unit column is “(-)” for unitless
