This script is intended to be an interactive data proccessing utility for data
collected by the MPMS 3. Only magnetization and susceptibility data may be analyzed
with this script. The automation assumes that standard data collection parameters
are used.

MPMS .dat files should first be exported to a CSV with Column Headers, using full
Headers will result in an error. If the CSV was erroneously exported, it can be 
edited by manually removing the cabbage at the top until the expected shape is 
achieved.

Usage:
It is highly recommended that both the MPMS file you wish to process and this 
script are in the same directory, otherwise you must use the absolute file
path which needs to be input as a raw string, i.e. r'lorem ipsum'.

data_object = MPMS_Dataset('MPMS_export_file.csv')
data_object.Phi_Export()
data_object.Plot(data='XT')

The class object retains all attributes calculated in processing the data; XT,
sus_T, mag_dict, etc. This fact can be taken advantage of if it is desirous to
do downstream analysis in python. However, it is highly recommended to use Phi.

This script contains a block which auto-detects and enables simplified usage 
from the command line:

    In the console (powershell, command line, etc.) navigate to the work
    directory containing a copy of this script and the desired MPMS data 
    file. (pasting can be accomplished with a right click) e.g.
        >cd ".\work_dir"
        
    Then invoke python, passing this script then the data file as positional 
    arguments:
        >python MPMS_Wizard.py "2521413413_data_file.csv"
    
    Follow the directions that appear on screen and export it for analysis in 
    Phi.
        
Completed 3/11/26 by Joshua Mengell (mengell@unm.edu), questions are less likely
to be able to be answered as time passes.    
