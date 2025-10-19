## GA4 TrimGalore batch jobs @ OSC
## General information
- ### Author: Deng Yaxin
- ### Date: 2025-10-19
- ### Environment: OSC Pitzer via VS Code
- ### Working dir: /fs/ess/PAS2880/users/dengyaxin1156/GA4

## Part A
### 1. Start a VS Code session at OSC in the folder /fs/ess/PAS2880/users/$USER. Create a new dir for this assignment, /fs/ess/PAS2880/users/$USER/GA4, and switch to that folder in VS Code using the “Open Folder” option. This should be your working dir for the entire assignment.
I used the following command:
```bash
mkdir -p GA4
```
Open Folder: /fs/ess/PAS2880/users/dengyaxin1156/GA4
### 2. Initialize a Git repository. Commit to the repo throughout the assignment as you see fit, but at least once for each “Part” of this assignment. Use and commit a .gitignore file as appropriate. (Tip: Many of you would do well to recall the feedback you got on your Git repo from the previous assignment!)
I used the following command:
```bash
git init
git config user.name "dengyaxin1156"
git config --global user.email "dengyaxin1156@hotmail.com"
echo "results/" > .gitignore
echo "slurm-*.out" >> .gitignore
echo "*.html" >> .gitignore
echo "*.zip" >> .gitignore
cat .gitignore
```
The output was:
```
results/
slurm-*.out
*.html
*.zip
```

### 3. Inside dir GA4, create a README.md file and open it in the VS Code editor. Use this file throughout the assigment to add your answers where appropriate.
I used the following command:
```bash
touch README.md
```
### 4. Inside dir GA4, also create dirs scripts and results. We’ll make your dir self-contained again (like a typical situation for a research project) by copying some data into it:
I used the following  command:
``` bash
mkdir -p scripts results
ls
cp -rv ../garrigos-data/fastq data
```
The output was:
```
README.md  results  scripts
```
### 5. As a starting script, store the code below in a shell script scripts/trimgalore.sh. This is a script to run TrimGalore, which should be very similar to your final script from last week’s exercises.
I used the following command:
```bash
git add .gitignore README.md
git commit -m "Part A: init repo"

touch scripts/trimgalore.sh

git add scripts/trimgalore.sh
git commit -m "Part A: TrimGalore script (no Slurm)"
```
The output was:
```
 2 files changed, 40 insertions(+), 9 deletions(-)
 create mode 100644 .gitignore

 [main afe6842] Part A: TrimGalore script (no Slurm)
 1 file changed, 38 insertions(+)
 create mode 100644 scripts/trimgalore.sh
 ```
## Part B
### 6. Add Sbatch options to the top of the TrimGalore shell script to specify:
The account/project you want to use
The number of cores you want to reserve: use 8
The amount of time you want to reserve: use 30 minutes
The desired file name of Slurm log file
That Slurm should email you upon job failure
Optional: you can try other Sbatch options you’d like to test

I add the code as the following command after "#!/bin/bash":
```
#SBATCH --account=PAS2880
#SBATCH --cpus-per-task=8
#SBATCH --time=30
#SBATCH --mail-type=FAIL
#SBATCH --output=slurm-trimgalore-%j.out
```
### 7. By printing and scanning through the TrimGalore help info once again (see last week’s exercises), find the TrimGalore option that specifies how many cores it can use – add the relevant line(s) from the TrimGalore help info to your README.md. In the script, change the trim_galore command accordingly to use the available number of cores.
I use the following command:
```bash
apptainer exec oras://community.wave.seqera.io/library/trim-galore:0.6.10--bc38c9238980c80e trim_galore --help
```
The output about cores was:
```
-j/--cores INT          Number of cores to be used for trimming [default: 1].
```
I add the code as the following command after "apptainer exec "$TRIMGALORE_CONTAINER" \
trim_galore \
--paired \
--fastqc \"
```
--cores 8\
```
### 8.To test the script and batch job submission, submit the script as a batch job only for sample ERR10802863.


### 9. Monitor the job, and when it’s done, check that everything went well (if it didn’t, redo until you get it right). In your README.md, explain your monitoring and checking process. Then, remove all outputs (Slurm log files and TrimGalore output files) produced by this test-run.
```