## GA4 TrimGalore assignment @ OSC

### Author: Yaxin Deng
### Date: 2025-10-19
### Environment: OSC Pitzer via VS Code
### Working dir: /fs/ess/PAS2880/users/dengyaxin1156/GA4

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
git commit -m "Part A: TrimGalore script no Slurm"
```
The output was:
```
 2 files changed, 40 insertions(+), 9 deletions(-)
 create mode 100644 .gitignore

 [main afe6842] Part A: TrimGalore script no Slurm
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
I use the following command:
```bash
R1=data/ERR10802863_R1.fastq.gz
R2=data/ERR10802863_R2.fastq.gz
outdir=results/trimgalore
sbatch scripts/trimgalore.sh "$R1" "$R2" "$outdir"
```
The output was:
```
Submitted batch job 37871293
```


### 9. Monitor the job, and when it’s done, check that everything went well (if it didn’t, redo until you get it right). In your README.md, explain your monitoring and checking process. Then, remove all outputs (Slurm log files and TrimGalore output files) produced by this test-run.
I use the following command:
```bash
squeue -u dengyaxin1156
```
The output was:
```
JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
          37871293       cpu trimgalo dengyaxi  R       0:14      1 p0016
          37867244       cpu ondemand dengyaxi  R    4:01:03      1 p0224
```
Then I used the following command:
```bash
tail slurm-trimgalore-*.out
```
The output was:
```
Approx 50% complete for ERR10802863_R2_val_2.fq.gz
Approx 55% complete for ERR10802863_R2_val_2.fq.gz
Approx 60% complete for ERR10802863_R2_val_2.fq.gz
Approx 65% complete for ERR10802863_R2_val_2.fq.gz
Approx 70% complete for ERR10802863_R2_val_2.fq.gz
Approx 75% complete for ERR10802863_R2_val_2.fq.gz
Approx 80% complete for ERR10802863_R2_val_2.fq.gz
Approx 85% complete for ERR10802863_R2_val_2.fq.gz
Approx 90% complete for ERR10802863_R2_val_2.fq.gz
Approx 95% complete for ERR10802863_R2_val_2.fq.gz
```
Then I used the following command again:
```bash
tail slurm-trimgalore-*.out
```
The output was:
```
NFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 04:53:11 PM EDT 2025
```
Then I used the following command:
```
rm -rf results/trimgalore/*
rm slurm-trimgalore-*.out
```
### 10. Illumina sequencing uses colors to distinguish between nucleotides as they are being added during the sequencing-by-synthesis process. However, newer Illumina machines (Nextseq and Novaseq) use a different color chemistry than older ones, and this newer chemistry suffers from an artefact that can erroneously produce strings of Gs (“poly-G”) with high quality scores. Those Gs should really be Ns instead, and occur especially at the end of reverse (R2) reads.

In the FastQC outputs for the R2 file that you just produced with TrimGalore (recall that it runs FastQC after trimmming!), do you see any evidence for this problem? Explain.

My answer is:

 **Newer Illumina platforms like NextSeq and NovaSeq rely on a two-color detection system. In this setup, the absence of any fluorescent signal is interpreted as a G base. When the signal strength drops toward the end of a sequencing read, the instrument may mistakenly assign a string of Gs. This phenomenon, known as a poly-G tail, typically appears at the 3′ end of R2 reads and can introduce errors in downstream analyses.**

In the original R2 FastQC report, there is no clear spike of G content at the 3′ end, and GC content remains stable.
There is also no “poly-G tail” warning.
Therefore, this dataset does not show evidence of the common poly-G artifact seen in some NextSeq/NovaSeq data.
The FAIL status in the base content module is due to base composition bias, not poly-G tails.
### 11.We’ll assume that the data was indeed produced with the newer Illumina color chemistry. In the TrimGalore help info, find the relevant TrimGalore option to deal with the poly-G probelm, and again add the relevant line(s) from the help info to your README.md. Then, use the TrimGalore option you found, but don’t change the quality score threshold from the default.

My answer is: **I downloaded and then opened ERR10802863_R2_val_2_fastqc.html in my browser.
Newer Illumina platforms like NextSeq and NovaSeq use a two-color detection system. Poly-G artifacts can appear at the 3′ end of R2 reads, visible as a spike in G content in the FastQC “Per base sequence content” plot.
For this dataset, I did not see a sharp increase in G content at the 3′ end of R2. The GC content is stable and there is no warning related to poly-G tails. This suggests that the dataset does not have a strong poly-G problem.**

I used the following command:
```bash
apptainer exec oras://community.wave.seqera.io/library/trim-galore:0.6.10--bc38c9238980c80e trim_galore --help
```

The '--polyG' option was mentioned in the assignment notes to remove poly-G tails for NextSeq and NovaSeq data. 
However, this option was not shown in the current container help output. 

And I read again, I found that:
```
--2colour/--nextseq INT This enables the option '--nextseq-trim=3'CUTOFF' within Cutadapt, which will set a quality
cutoff (that is normally given with -q instead), but qualities of G bases are ignored.
This trimming is in common for the NextSeq- and NovaSeq-platforms, where basecalls without any signal are called as high-quality G bases. This is mutually exlusive with '-q INT'.
```
### 12. Rerun TrimGalore with the added color-chemistry option. Check all outputs and confirm that usage of this option made a difference. Then, remove all outputs produced by this test-run again.

The recommended cutoff is 20 (Q20), which corresponds to a 1% error rate and is commonly used as the default trimming threshold.

I use **"--nextseq 20"** to trim poly-G tails.
So I add **"--nextseq 20 \"** in the 
"apptainer exec "$TRIMGALORE_CONTAINER" \
trim_galore \
--paired \
--fastqc \
--nextseq 20 \ 
--cores 8\
--output_dir "$outdir" \
"$R1" \
"$R2""

Then I used the following command:
```bash
R1=data/ERR10802863_R1.fastq.gz
R2=data/ERR10802863_R2.fastq.gz
outdir=results/trimgalore_nextseq

sbatch scripts/trimgalore.sh "$R1" "$R2" "$outdir" "--nextseq 20"
```
The output was: "Submitted batch job 37876734"
Then I used the following command:
```bash
rm -r results/trimgalore_nextseq
```
I cleaned test outputs.
### 13. Write a for loop in your README.md to submit a TrimGalore batch job for each pair of FASTQ files that you have in your data dir.
I used the following command:
```bash
for R1 in data/ERR1080286*_R1.fastq.gz; do
    R2=${R1/_R1/_R2}
    outdir="results/trimgalore"
    sbatch scripts/trimgalore.sh "$R1" "$R2" "$outdir"
done
```
The output was:
```
Submitted batch job 37876754
Submitted batch job 37876755
Submitted batch job 37876756
Submitted batch job 37876757
Submitted batch job 37876758
```
### 14. Monitor the batch jobs and when they are done, check that everything went well (if it didn’t, redo until you get it right). In your README.md, explain your monitoring and checking process. In this case, it is appropriate to keep the Slurm log files: move them into a dir logs within the TrimGalore output dir.
I used the following command:
```
squeue -u "dengyaxin1156"

tail -n 50 slurm-*.out

ls -lh results/trimgalore

mkdir -p results/trimgalore/logs
mv slurm-trimgalore-*.out results/trimgalore/logs/
```
The output was:
```

JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
   37867244       cpu ondemand dengyaxi  R    9:56:16      1 p0224

  ==> slurm-trimgalore-37872183.out <==
Approx 65% complete for ERR10802863_R1_val_1.fq.gz
Approx 70% complete for ERR10802863_R1_val_1.fq.gz
Approx 75% complete for ERR10802863_R1_val_1.fq.gz
Approx 80% complete for ERR10802863_R1_val_1.fq.gz
Approx 85% complete for ERR10802863_R1_val_1.fq.gz
Approx 90% complete for ERR10802863_R1_val_1.fq.gz
Approx 95% complete for ERR10802863_R1_val_1.fq.gz
Analysis complete for ERR10802863_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802863_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802863_R2_val_2.fq.gz
Approx 5% complete for ERR10802863_R2_val_2.fq.gz
Approx 10% complete for ERR10802863_R2_val_2.fq.gz
Approx 15% complete for ERR10802863_R2_val_2.fq.gz
Approx 20% complete for ERR10802863_R2_val_2.fq.gz
Approx 25% complete for ERR10802863_R2_val_2.fq.gz
Approx 30% complete for ERR10802863_R2_val_2.fq.gz
Approx 35% complete for ERR10802863_R2_val_2.fq.gz
Approx 40% complete for ERR10802863_R2_val_2.fq.gz
Approx 45% complete for ERR10802863_R2_val_2.fq.gz
Approx 50% complete for ERR10802863_R2_val_2.fq.gz
Approx 55% complete for ERR10802863_R2_val_2.fq.gz
Approx 60% complete for ERR10802863_R2_val_2.fq.gz
Approx 65% complete for ERR10802863_R2_val_2.fq.gz
Approx 70% complete for ERR10802863_R2_val_2.fq.gz
Approx 75% complete for ERR10802863_R2_val_2.fq.gz
Approx 80% complete for ERR10802863_R2_val_2.fq.gz
Approx 85% complete for ERR10802863_R2_val_2.fq.gz
Approx 90% complete for ERR10802863_R2_val_2.fq.gz
Approx 95% complete for ERR10802863_R2_val_2.fq.gz
Analysis complete for ERR10802863_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802863_R1_trimmed.fq.gz and ERR10802863_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 05:16:07 PM EDT 2025

==> slurm-trimgalore-37875032.out <==
# Starting script trimgalore.sh
Sun Oct 19 06:29:42 PM EDT 2025
# Input R1 FASTQ file:      data/ERR10802863_R1.fastq.gz
# Input R2 FASTQ file:      data/ERR10802863_R2.fastq.gz
# Output dir:               results/trimgalore_polyG

INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs
Unknown option: polyg
Please respecify command line options

==> slurm-trimgalore-37876657.out <==
Approx 65% complete for ERR10802863_R1_val_1.fq.gz
Approx 70% complete for ERR10802863_R1_val_1.fq.gz
Approx 75% complete for ERR10802863_R1_val_1.fq.gz
Approx 80% complete for ERR10802863_R1_val_1.fq.gz
Approx 85% complete for ERR10802863_R1_val_1.fq.gz
Approx 90% complete for ERR10802863_R1_val_1.fq.gz
Approx 95% complete for ERR10802863_R1_val_1.fq.gz
Analysis complete for ERR10802863_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802863_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802863_R2_val_2.fq.gz
Approx 5% complete for ERR10802863_R2_val_2.fq.gz
Approx 10% complete for ERR10802863_R2_val_2.fq.gz
Approx 15% complete for ERR10802863_R2_val_2.fq.gz
Approx 20% complete for ERR10802863_R2_val_2.fq.gz
Approx 25% complete for ERR10802863_R2_val_2.fq.gz
Approx 30% complete for ERR10802863_R2_val_2.fq.gz
Approx 35% complete for ERR10802863_R2_val_2.fq.gz
Approx 40% complete for ERR10802863_R2_val_2.fq.gz
Approx 45% complete for ERR10802863_R2_val_2.fq.gz
Approx 50% complete for ERR10802863_R2_val_2.fq.gz
Approx 55% complete for ERR10802863_R2_val_2.fq.gz
Approx 60% complete for ERR10802863_R2_val_2.fq.gz
Approx 65% complete for ERR10802863_R2_val_2.fq.gz
Approx 70% complete for ERR10802863_R2_val_2.fq.gz
Approx 75% complete for ERR10802863_R2_val_2.fq.gz
Approx 80% complete for ERR10802863_R2_val_2.fq.gz
Approx 85% complete for ERR10802863_R2_val_2.fq.gz
Approx 90% complete for ERR10802863_R2_val_2.fq.gz
Approx 95% complete for ERR10802863_R2_val_2.fq.gz
Analysis complete for ERR10802863_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802863_R1_trimmed.fq.gz and ERR10802863_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 09:49:02 PM EDT 2025

==> slurm-trimgalore-37876734.out <==
Approx 65% complete for ERR10802863_R1_val_1.fq.gz
Approx 70% complete for ERR10802863_R1_val_1.fq.gz
Approx 75% complete for ERR10802863_R1_val_1.fq.gz
Approx 80% complete for ERR10802863_R1_val_1.fq.gz
Approx 85% complete for ERR10802863_R1_val_1.fq.gz
Approx 90% complete for ERR10802863_R1_val_1.fq.gz
Approx 95% complete for ERR10802863_R1_val_1.fq.gz
Analysis complete for ERR10802863_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802863_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802863_R2_val_2.fq.gz
Approx 5% complete for ERR10802863_R2_val_2.fq.gz
Approx 10% complete for ERR10802863_R2_val_2.fq.gz
Approx 15% complete for ERR10802863_R2_val_2.fq.gz
Approx 20% complete for ERR10802863_R2_val_2.fq.gz
Approx 25% complete for ERR10802863_R2_val_2.fq.gz
Approx 30% complete for ERR10802863_R2_val_2.fq.gz
Approx 35% complete for ERR10802863_R2_val_2.fq.gz
Approx 40% complete for ERR10802863_R2_val_2.fq.gz
Approx 45% complete for ERR10802863_R2_val_2.fq.gz
Approx 50% complete for ERR10802863_R2_val_2.fq.gz
Approx 55% complete for ERR10802863_R2_val_2.fq.gz
Approx 60% complete for ERR10802863_R2_val_2.fq.gz
Approx 65% complete for ERR10802863_R2_val_2.fq.gz
Approx 70% complete for ERR10802863_R2_val_2.fq.gz
Approx 75% complete for ERR10802863_R2_val_2.fq.gz
Approx 80% complete for ERR10802863_R2_val_2.fq.gz
Approx 85% complete for ERR10802863_R2_val_2.fq.gz
Approx 90% complete for ERR10802863_R2_val_2.fq.gz
Approx 95% complete for ERR10802863_R2_val_2.fq.gz
Analysis complete for ERR10802863_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802863_R1_trimmed.fq.gz and ERR10802863_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:10:05 PM EDT 2025

==> slurm-trimgalore-37876754.out <==
Approx 65% complete for ERR10802863_R1_val_1.fq.gz
Approx 70% complete for ERR10802863_R1_val_1.fq.gz
Approx 75% complete for ERR10802863_R1_val_1.fq.gz
Approx 80% complete for ERR10802863_R1_val_1.fq.gz
Approx 85% complete for ERR10802863_R1_val_1.fq.gz
Approx 90% complete for ERR10802863_R1_val_1.fq.gz
Approx 95% complete for ERR10802863_R1_val_1.fq.gz
Analysis complete for ERR10802863_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802863_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802863_R2_val_2.fq.gz
Approx 5% complete for ERR10802863_R2_val_2.fq.gz
Approx 10% complete for ERR10802863_R2_val_2.fq.gz
Approx 15% complete for ERR10802863_R2_val_2.fq.gz
Approx 20% complete for ERR10802863_R2_val_2.fq.gz
Approx 25% complete for ERR10802863_R2_val_2.fq.gz
Approx 30% complete for ERR10802863_R2_val_2.fq.gz
Approx 35% complete for ERR10802863_R2_val_2.fq.gz
Approx 40% complete for ERR10802863_R2_val_2.fq.gz
Approx 45% complete for ERR10802863_R2_val_2.fq.gz
Approx 50% complete for ERR10802863_R2_val_2.fq.gz
Approx 55% complete for ERR10802863_R2_val_2.fq.gz
Approx 60% complete for ERR10802863_R2_val_2.fq.gz
Approx 65% complete for ERR10802863_R2_val_2.fq.gz
Approx 70% complete for ERR10802863_R2_val_2.fq.gz
Approx 75% complete for ERR10802863_R2_val_2.fq.gz
Approx 80% complete for ERR10802863_R2_val_2.fq.gz
Approx 85% complete for ERR10802863_R2_val_2.fq.gz
Approx 90% complete for ERR10802863_R2_val_2.fq.gz
Approx 95% complete for ERR10802863_R2_val_2.fq.gz
Analysis complete for ERR10802863_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802863_R1_trimmed.fq.gz and ERR10802863_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:42 PM EDT 2025

==> slurm-trimgalore-37876755.out <==
Approx 65% complete for ERR10802864_R1_val_1.fq.gz
Approx 70% complete for ERR10802864_R1_val_1.fq.gz
Approx 75% complete for ERR10802864_R1_val_1.fq.gz
Approx 80% complete for ERR10802864_R1_val_1.fq.gz
Approx 85% complete for ERR10802864_R1_val_1.fq.gz
Approx 90% complete for ERR10802864_R1_val_1.fq.gz
Approx 95% complete for ERR10802864_R1_val_1.fq.gz
Analysis complete for ERR10802864_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802864_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802864_R2_val_2.fq.gz
Approx 5% complete for ERR10802864_R2_val_2.fq.gz
Approx 10% complete for ERR10802864_R2_val_2.fq.gz
Approx 15% complete for ERR10802864_R2_val_2.fq.gz
Approx 20% complete for ERR10802864_R2_val_2.fq.gz
Approx 25% complete for ERR10802864_R2_val_2.fq.gz
Approx 30% complete for ERR10802864_R2_val_2.fq.gz
Approx 35% complete for ERR10802864_R2_val_2.fq.gz
Approx 40% complete for ERR10802864_R2_val_2.fq.gz
Approx 45% complete for ERR10802864_R2_val_2.fq.gz
Approx 50% complete for ERR10802864_R2_val_2.fq.gz
Approx 55% complete for ERR10802864_R2_val_2.fq.gz
Approx 60% complete for ERR10802864_R2_val_2.fq.gz
Approx 65% complete for ERR10802864_R2_val_2.fq.gz
Approx 70% complete for ERR10802864_R2_val_2.fq.gz
Approx 75% complete for ERR10802864_R2_val_2.fq.gz
Approx 80% complete for ERR10802864_R2_val_2.fq.gz
Approx 85% complete for ERR10802864_R2_val_2.fq.gz
Approx 90% complete for ERR10802864_R2_val_2.fq.gz
Approx 95% complete for ERR10802864_R2_val_2.fq.gz
Analysis complete for ERR10802864_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802864_R1_trimmed.fq.gz and ERR10802864_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:40 PM EDT 2025

==> slurm-trimgalore-37876756.out <==
Approx 65% complete for ERR10802865_R1_val_1.fq.gz
Approx 70% complete for ERR10802865_R1_val_1.fq.gz
Approx 75% complete for ERR10802865_R1_val_1.fq.gz
Approx 80% complete for ERR10802865_R1_val_1.fq.gz
Approx 85% complete for ERR10802865_R1_val_1.fq.gz
Approx 90% complete for ERR10802865_R1_val_1.fq.gz
Approx 95% complete for ERR10802865_R1_val_1.fq.gz
Analysis complete for ERR10802865_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802865_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802865_R2_val_2.fq.gz
Approx 5% complete for ERR10802865_R2_val_2.fq.gz
Approx 10% complete for ERR10802865_R2_val_2.fq.gz
Approx 15% complete for ERR10802865_R2_val_2.fq.gz
Approx 20% complete for ERR10802865_R2_val_2.fq.gz
Approx 25% complete for ERR10802865_R2_val_2.fq.gz
Approx 30% complete for ERR10802865_R2_val_2.fq.gz
Approx 35% complete for ERR10802865_R2_val_2.fq.gz
Approx 40% complete for ERR10802865_R2_val_2.fq.gz
Approx 45% complete for ERR10802865_R2_val_2.fq.gz
Approx 50% complete for ERR10802865_R2_val_2.fq.gz
Approx 55% complete for ERR10802865_R2_val_2.fq.gz
Approx 60% complete for ERR10802865_R2_val_2.fq.gz
Approx 65% complete for ERR10802865_R2_val_2.fq.gz
Approx 70% complete for ERR10802865_R2_val_2.fq.gz
Approx 75% complete for ERR10802865_R2_val_2.fq.gz
Approx 80% complete for ERR10802865_R2_val_2.fq.gz
Approx 85% complete for ERR10802865_R2_val_2.fq.gz
Approx 90% complete for ERR10802865_R2_val_2.fq.gz
Approx 95% complete for ERR10802865_R2_val_2.fq.gz
Analysis complete for ERR10802865_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802865_R1_trimmed.fq.gz and ERR10802865_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:42 PM EDT 2025

==> slurm-trimgalore-37876757.out <==
Approx 65% complete for ERR10802866_R1_val_1.fq.gz
Approx 70% complete for ERR10802866_R1_val_1.fq.gz
Approx 75% complete for ERR10802866_R1_val_1.fq.gz
Approx 80% complete for ERR10802866_R1_val_1.fq.gz
Approx 85% complete for ERR10802866_R1_val_1.fq.gz
Approx 90% complete for ERR10802866_R1_val_1.fq.gz
Approx 95% complete for ERR10802866_R1_val_1.fq.gz
Analysis complete for ERR10802866_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802866_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802866_R2_val_2.fq.gz
Approx 5% complete for ERR10802866_R2_val_2.fq.gz
Approx 10% complete for ERR10802866_R2_val_2.fq.gz
Approx 15% complete for ERR10802866_R2_val_2.fq.gz
Approx 20% complete for ERR10802866_R2_val_2.fq.gz
Approx 25% complete for ERR10802866_R2_val_2.fq.gz
Approx 30% complete for ERR10802866_R2_val_2.fq.gz
Approx 35% complete for ERR10802866_R2_val_2.fq.gz
Approx 40% complete for ERR10802866_R2_val_2.fq.gz
Approx 45% complete for ERR10802866_R2_val_2.fq.gz
Approx 50% complete for ERR10802866_R2_val_2.fq.gz
Approx 55% complete for ERR10802866_R2_val_2.fq.gz
Approx 60% complete for ERR10802866_R2_val_2.fq.gz
Approx 65% complete for ERR10802866_R2_val_2.fq.gz
Approx 70% complete for ERR10802866_R2_val_2.fq.gz
Approx 75% complete for ERR10802866_R2_val_2.fq.gz
Approx 80% complete for ERR10802866_R2_val_2.fq.gz
Approx 85% complete for ERR10802866_R2_val_2.fq.gz
Approx 90% complete for ERR10802866_R2_val_2.fq.gz
Approx 95% complete for ERR10802866_R2_val_2.fq.gz
Analysis complete for ERR10802866_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802866_R1_trimmed.fq.gz and ERR10802866_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:41 PM EDT 2025

==> slurm-trimgalore-37876758.out <==
Approx 65% complete for ERR10802867_R1_val_1.fq.gz
Approx 70% complete for ERR10802867_R1_val_1.fq.gz
Approx 75% complete for ERR10802867_R1_val_1.fq.gz
Approx 80% complete for ERR10802867_R1_val_1.fq.gz
Approx 85% complete for ERR10802867_R1_val_1.fq.gz
Approx 90% complete for ERR10802867_R1_val_1.fq.gz
Approx 95% complete for ERR10802867_R1_val_1.fq.gz
Analysis complete for ERR10802867_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802867_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802867_R2_val_2.fq.gz
Approx 5% complete for ERR10802867_R2_val_2.fq.gz
Approx 10% complete for ERR10802867_R2_val_2.fq.gz
Approx 15% complete for ERR10802867_R2_val_2.fq.gz
Approx 20% complete for ERR10802867_R2_val_2.fq.gz
Approx 25% complete for ERR10802867_R2_val_2.fq.gz
Approx 30% complete for ERR10802867_R2_val_2.fq.gz
Approx 35% complete for ERR10802867_R2_val_2.fq.gz
Approx 40% complete for ERR10802867_R2_val_2.fq.gz
Approx 45% complete for ERR10802867_R2_val_2.fq.gz
Approx 50% complete for ERR10802867_R2_val_2.fq.gz
Approx 55% complete for ERR10802867_R2_val_2.fq.gz
Approx 60% complete for ERR10802867_R2_val_2.fq.gz
Approx 65% complete for ERR10802867_R2_val_2.fq.gz
Approx 70% complete for ERR10802867_R2_val_2.fq.gz
Approx 75% complete for ERR10802867_R2_val_2.fq.gz
Approx 80% complete for ERR10802867_R2_val_2.fq.gz
Approx 85% complete for ERR10802867_R2_val_2.fq.gz
Approx 90% complete for ERR10802867_R2_val_2.fq.gz
Approx 95% complete for ERR10802867_R2_val_2.fq.gz
Analysis complete for ERR10802867_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802867_R1_trimmed.fq.gz and ERR10802867_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:40 PM EDT 2025

==> slurm-trimgalore-37876759.out <==
Approx 65% complete for ERR10802868_R1_val_1.fq.gz
Approx 70% complete for ERR10802868_R1_val_1.fq.gz
Approx 75% complete for ERR10802868_R1_val_1.fq.gz
Approx 80% complete for ERR10802868_R1_val_1.fq.gz
Approx 85% complete for ERR10802868_R1_val_1.fq.gz
Approx 90% complete for ERR10802868_R1_val_1.fq.gz
Approx 95% complete for ERR10802868_R1_val_1.fq.gz
Analysis complete for ERR10802868_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802868_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802868_R2_val_2.fq.gz
Approx 5% complete for ERR10802868_R2_val_2.fq.gz
Approx 10% complete for ERR10802868_R2_val_2.fq.gz
Approx 15% complete for ERR10802868_R2_val_2.fq.gz
Approx 20% complete for ERR10802868_R2_val_2.fq.gz
Approx 25% complete for ERR10802868_R2_val_2.fq.gz
Approx 30% complete for ERR10802868_R2_val_2.fq.gz
Approx 35% complete for ERR10802868_R2_val_2.fq.gz
Approx 40% complete for ERR10802868_R2_val_2.fq.gz
Approx 45% complete for ERR10802868_R2_val_2.fq.gz
Approx 50% complete for ERR10802868_R2_val_2.fq.gz
Approx 55% complete for ERR10802868_R2_val_2.fq.gz
Approx 60% complete for ERR10802868_R2_val_2.fq.gz
Approx 65% complete for ERR10802868_R2_val_2.fq.gz
Approx 70% complete for ERR10802868_R2_val_2.fq.gz
Approx 75% complete for ERR10802868_R2_val_2.fq.gz
Approx 80% complete for ERR10802868_R2_val_2.fq.gz
Approx 85% complete for ERR10802868_R2_val_2.fq.gz
Approx 90% complete for ERR10802868_R2_val_2.fq.gz
Approx 95% complete for ERR10802868_R2_val_2.fq.gz
Analysis complete for ERR10802868_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802868_R1_trimmed.fq.gz and ERR10802868_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:40 PM EDT 2025

==> slurm-trimgalore-37876760.out <==
Approx 65% complete for ERR10802869_R1_val_1.fq.gz
Approx 70% complete for ERR10802869_R1_val_1.fq.gz
Approx 75% complete for ERR10802869_R1_val_1.fq.gz
Approx 80% complete for ERR10802869_R1_val_1.fq.gz
Approx 85% complete for ERR10802869_R1_val_1.fq.gz
Approx 90% complete for ERR10802869_R1_val_1.fq.gz
Approx 95% complete for ERR10802869_R1_val_1.fq.gz
Analysis complete for ERR10802869_R1_val_1.fq.gz

  >>> Now running FastQC on the validated data ERR10802869_R2_val_2.fq.gz<<<

application/gzip
Started analysis of ERR10802869_R2_val_2.fq.gz
Approx 5% complete for ERR10802869_R2_val_2.fq.gz
Approx 10% complete for ERR10802869_R2_val_2.fq.gz
Approx 15% complete for ERR10802869_R2_val_2.fq.gz
Approx 20% complete for ERR10802869_R2_val_2.fq.gz
Approx 25% complete for ERR10802869_R2_val_2.fq.gz
Approx 30% complete for ERR10802869_R2_val_2.fq.gz
Approx 35% complete for ERR10802869_R2_val_2.fq.gz
Approx 40% complete for ERR10802869_R2_val_2.fq.gz
Approx 45% complete for ERR10802869_R2_val_2.fq.gz
Approx 50% complete for ERR10802869_R2_val_2.fq.gz
Approx 55% complete for ERR10802869_R2_val_2.fq.gz
Approx 60% complete for ERR10802869_R2_val_2.fq.gz
Approx 65% complete for ERR10802869_R2_val_2.fq.gz
Approx 70% complete for ERR10802869_R2_val_2.fq.gz
Approx 75% complete for ERR10802869_R2_val_2.fq.gz
Approx 80% complete for ERR10802869_R2_val_2.fq.gz
Approx 85% complete for ERR10802869_R2_val_2.fq.gz
Approx 90% complete for ERR10802869_R2_val_2.fq.gz
Approx 95% complete for ERR10802869_R2_val_2.fq.gz
Analysis complete for ERR10802869_R2_val_2.fq.gz
Deleting both intermediate output files ERR10802869_R1_trimmed.fq.gz and ERR10802869_R2_trimmed.fq.gz

====================================================================================================


# TrimGalore version:
INFO:    Using cached SIF image
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 10:34:40 PM EDT 2025


total 303M
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.4K Oct 19 22:34 ERR10802863_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 679K Oct 19 22:34 ERR10802863_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 356K Oct 19 22:34 ERR10802863_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  20M Oct 19 22:34 ERR10802863_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.3K Oct 19 22:34 ERR10802863_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 681K Oct 19 22:34 ERR10802863_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 345K Oct 19 22:34 ERR10802863_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  20M Oct 19 22:34 ERR10802863_R2_val_2.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.6K Oct 19 22:34 ERR10802864_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 678K Oct 19 22:34 ERR10802864_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 356K Oct 19 22:34 ERR10802864_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802864_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.5K Oct 19 22:34 ERR10802864_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 679K Oct 19 22:34 ERR10802864_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 344K Oct 19 22:34 ERR10802864_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  22M Oct 19 22:34 ERR10802864_R2_val_2.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.6K Oct 19 22:34 ERR10802865_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 690K Oct 19 22:34 ERR10802865_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 373K Oct 19 22:34 ERR10802865_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802865_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 3.2K Oct 19 22:34 ERR10802865_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 683K Oct 19 22:34 ERR10802865_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 350K Oct 19 22:34 ERR10802865_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  22M Oct 19 22:34 ERR10802865_R2_val_2.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.5K Oct 19 22:34 ERR10802866_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 677K Oct 19 22:34 ERR10802866_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 353K Oct 19 22:34 ERR10802866_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802866_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.5K Oct 19 22:34 ERR10802866_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 679K Oct 19 22:34 ERR10802866_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 346K Oct 19 22:34 ERR10802866_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802866_R2_val_2.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.3K Oct 19 22:34 ERR10802867_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 677K Oct 19 22:34 ERR10802867_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 355K Oct 19 22:34 ERR10802867_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802867_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.5K Oct 19 22:34 ERR10802867_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 678K Oct 19 22:34 ERR10802867_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 343K Oct 19 22:34 ERR10802867_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  22M Oct 19 22:34 ERR10802867_R2_val_2.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.6K Oct 19 22:34 ERR10802868_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 678K Oct 19 22:34 ERR10802868_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 360K Oct 19 22:34 ERR10802868_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802868_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.4K Oct 19 22:34 ERR10802868_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 682K Oct 19 22:34 ERR10802868_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 353K Oct 19 22:34 ERR10802868_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802868_R2_val_2.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.5K Oct 19 22:34 ERR10802869_R1.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 678K Oct 19 22:34 ERR10802869_R1_val_1_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 354K Oct 19 22:34 ERR10802869_R1_val_1_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  20M Oct 19 22:34 ERR10802869_R1_val_1.fq.gz
-rw-rw----+ 1 dengyaxin1156 PAS2880 2.6K Oct 19 22:34 ERR10802869_R2.fastq.gz_trimming_report.txt
-rw-rw----+ 1 dengyaxin1156 PAS2880 680K Oct 19 22:34 ERR10802869_R2_val_2_fastqc.html
-rw-rw----+ 1 dengyaxin1156 PAS2880 344K Oct 19 22:34 ERR10802869_R2_val_2_fastqc.zip
-rw-rw----+ 1 dengyaxin1156 PAS2880  21M Oct 19 22:34 ERR10802869_R2_val_2.fq.gz
```
## Part D
### 15. Create a repository on GitHub, connect it to your local repo, and push your local repo to GitHub.

I use the folowing command:
```bash
it remote add origin git@github.com:Yaxin-Deng/GA4-dengyaxin1156-final.git
git branch -M main
git push -u origin main
```
The output was:
```
Enumerating objects: 16, done.
Counting objects: 100% (16/16), done.
Delta compression using up to 40 threads
Compressing objects: 100% (12/12), done.
Writing objects: 100% (16/16), 3.62 KiB | 185.00 KiB/s, done.
Total 16 (delta 4), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (4/4), done.
To github.com:Yaxin-Deng/GA4-dengyaxin1156-final.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```