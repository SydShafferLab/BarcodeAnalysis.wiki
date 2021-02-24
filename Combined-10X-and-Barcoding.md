# Combined 10X and barcoding

## General work flow
To combine barcodes with 10X we insert transcribable lineage barcodes into cells and then perform 10X on those barcoded cells. 10X will capture the transcribed lineage barcode and attach it's cell barcode to it. From the completed 10X library prep we then use primers to amplify the barcode sequences out of the 10X material keeping both the 10X cell barcode and our lineage barcode in the amplified product. We then do paired end sequencing to capture the 10X barcode (Read1) as well as out barcode (Read2). In the end we have sequencing runs containing the gene expression data of single cells and a sequencing run with all the barcodes. This code allow you to combine these sequencing runs so that you can attribute lineage barcodes to specific cells sequenced in your 10X run. Specifically these scripts take the barcode sequencing run and modifies the R2 files and creates some files needed to run the Feature Barcode Analysis (https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/3.1/using/feature-bc-analysis) pipeline written by 10X.

## Data input
To Run this pipeline you will need the fastq files generated from sequencing your lineage barcodes. If you want to follow through these instruction all the way to combining with the 10X sequencing runs then you will also need to have the output from cellranger mkfastq for all the samples that were barcoded.

## Setting up the environment (you should only need to do this once)
   All this code is run on the pmacs cluster as starcode is very memory intensive.
NOTE: If you have already installed this file on the cluster and compiled starched start at step 9
 1. If you don’t already have it I recommend you download cyberduck (https://cyberduck.io) to easily interface with the cluster
 2. Once cyberduck is installed, open it, hit open connection, in the top drop-down menu select "SFTP(SSH File Transfer Protocol)", for server type in "mercury.pmacs.upenn.edu", enter your PMACS username and password, and hit connect.
 3. Download all the files in this GitHub repository by hitting the green "Code" button above on this page, and select "Download ZIP"
 4. Drag and drop the downloaded file "BarcodeAnalysis-main" into your home directory in cyberduck (for future steps to work without modification this needs to be in your home directory, in cyberduck the drop down should read "/home/username")
 5. Change the file name from "BarcodeAnalysis-main" to simply "BarcodeAnalysis"
 6. To set up the virtual environment containing the necessary dependencies, open up terminal and type in `ssh <username>@consign.pmacs.upenn.edu` replacing <username> with your PMACS username, and hit enter. Then enter your PMACS password and hit enter
 7. You should now be in a session on the terminal.Enter `bsub -Is bash` to start up a node
 8. the first step is to compile starcode by running: `make -C /home/<username>/BarcodeAnalysis/starcode`
 9. We will now make sure we are in the correct python version by entering the command `module load python/3.6.3`. If this worked you should be able to enter `python --version` and see the output `Python 3.6.3`
 10. enter `cd /home/<username>/BarcodeAnalysis/` replacing <username> with your PMACS username. (tip: to get paths of folders I usually right click on them in cyberduck, select "copy URL", and select either choice, and keep everything after ".edu")
 11. now set up your virtual environment by entering the line `python -m virtualenv 10xbc`
 12. next activate your virtual environment by entering `source /home/<username>/BarcodeAnalysis/10xbc/bin/activate`, replacing <username> with your PMACS username
 13. we can now install the necessary packages in this environment by running: `pip install -r /home/<username>/BarcodeAnalysis/10Xrequirements.txt`, replacing <username> with your PMACS username
 14. Your virtual environment is now ready. If you ever want to leave the virtual environment simply enter `deactivate`, every time you want to active the environment enter: `source /home/<username>/BarcodeAnalysis/bcenv/bin/activate`