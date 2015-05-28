（1）What is the file with "LDHs" or "LDHk" in the file name?                         
R: LDH is abbreviation of local diffusion homogeneity (Gong, Local diffusion homogeneity (LDH): an inter-voxel diffusion MRI metric for assessing inter-subject white matter variability, 2013, PLOS ONE).           
   The LDH of a given voxel was defined as the overall similarity of the diffusivity series within its nearest neighborhood. LDHs means the spearman coefficient is used to assess similarity while LDHk means kendall coefficient is applied.                    
   Also,The neighborhood can be 7 voxels (including the neighbors adjacent to the surface), 19 voxels (including the neighbors adjacent to the surface and edge) or 27 voxels (including the neighbors adjacent to the surface, edge and vertex) in the 3D image space. If spearman coefficient is used, the name of the resultant file may contain 06, 18, or 26. If kendall coefficient is applied, the name of the resultant file may contain 07, 19, 27. 

（2） When we used PANDA in mac and ubuntu, the program monitor table just show "wait" and the processing is not run.   
R: PANDA uses 'at' command to open a maltab and run jobs in background.        
   In mac, we use 'sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.atrun.plist' to enable 'at' command.      
   In Ubuntu, we can input "sudo apt-get install at" in the terminal to install "at" command.   
