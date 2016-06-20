Protein Data Bank (PDB) files created by some software like GROMACS, etc may not have a segment ID for each segment. This python script adds segment ID to the PDB file.

The script will convert input_file into output_file which is either Protein Data Bank type pdb file (or) Charmm type pdb file (key difference is in the way residue numbers are read when residue number > 999).

Often a pdb file may not have segment ID (like Gromacs generated pdb file). In such cases it might we difficult to visualize the molecule in VMD. In such cases we can use this script to add segment IDs to any pdb file.

 Automatically assign segment IDs when segid_info_file is not given :

### IDEA:   
New segments are created whenever the distance between C=O carbon and next residue N-H nitrogen is > 3.00A.
###  CAVEAT:  
The above idea will work only on protein/aminoacid files (when -s flag is not used)
          


Usage:  ./add_segid.py -f input -o output [-p pdb_format] [-n output_index] [-s segid_info_file]

    Input options
     -f  file   reqd  Input .pdb file (PDB.org/CHARMM/Gromacs pdb files)
     -o  file   reqd  Output .pdb file
     -p  string opt   Output PDB format "pdb" or "charmm"
                      default is "charmm" 
     -n  file   opt   Output index file with segids - used in Gromacs 
     -s  file   opt   Input segid_info_file with residue information for building segment IDs
                      eg segid_info_file:

                   1 - 13
                   14 - 30
                   31 - 270
               
               The above segid_info_file means that the 
               pdb input file has 3 segments
               with residue numbers 1-13, 14-30, 31-270.

               In case this file is not given as input the script 
               will automatically try to assign segment IDs. (read below)

    eg usage:
       1) ./add_segid.py -f 1BKV.pdb -o 1bkv.pdb -p pdb -n index_file.ndx
       2) ./add_segid.py -f 1BKV.pdb -o 1bkv.pdb -s resid.dat

    NOTE: If atom indices are not proper (like some PDB.org files)
          then the index file will not be consistent with .pdb file.
          In such cases use pdb2gmx first and get an output .pdb file.
          Then run this script.

          Double check the index file after you execute the script.

