### Instructions to run a job:
Please see "Troubleshooting FAQ" if you run into any trouble.
1. Log in to lab computer.
2. Shift + right click in Desktop to see dropdown menu, click "Open PowerShell window here".
3. Clone specific branch from this git repository, replacing develop_FNAL with branch of choice:
```
git clone -b develop_FNAL https://github.com/HGCAL-SiPM-on-Tile-FNAL/openpnp_SiPM-on-Tile-FNAL.git
```
4. Compile the code:
```
mvn package
```
5. Shut off the PnP machine by pressing and twisting on the red "Emergency Stop" button, turn it back on by pressing green "Power On" button.
6. Open the OpenPnP software:
```
.\openpnp.bat
```
7. Once the software GUI loads, turn on the software by pressing green power button on the bottom left under "Jog" tab of "Machine Controls".
8. "Home" the machine to its origin by pressing the yellow home button on the bottom left under "Jog" tab of "Machine Controls".
9. Press "Reset_Strip_Feeders.js" in the "Scripts" dropdown menu at the top to reset the tile pick up order from the tile loading tray.
10. Make sure tiles are physically loaded on the tile loading tray.
11. Open recent job by going to "File" -> "Open Recent Job..." -> "D8 Apr11 2022.job.xml".
12. Load job by pressing the name of job listed under "Job" tab on the top right.
13. Click the checkbox in the "Enabled" column and unclick the checkbox in the "Placed" column for tiles you want place. The "ID" of the tile is the tile location on the tileboard.
14. If everything is set, press green "play" arrow under "Job" tab on the top right to start processing the job.

### Instructions to test individual tiles:
1. Repeat Steps 1 through 10 above.
2. Press the tile ID to be tested (e.g. T18) under "Parts" tab on the top right panel of the GUI.
3. Pick up the part by clicking the red nozzle button under the "Parts" tab on the top right panel of the GUI.
4. Test the part alignment by clicking on "Test Alignment" button in the "Bottom Vision Settings" tab on the bottom right panel of the GUI.
5. Discard the part after the measurement by pressing the "Discard" button in the "Special" tab on the bottom left panel of the GUI.


### Branches:
* **develop_FNAL:** our "master" branch
* **develop_FNAL_test20220630:** testing out changes from "develop" branch
  * Automatically creates "CornerLog" and "JobData" directories
  * For measurements outside of a job, creates "Initialize_xx.csv" file where xx = OpenPnP software start timestamp
  * For measurements within a job, for each job creates "Job_xx.csv" file where xx = job start timestamp
* **develop:** maintained to be the same as "develop" branch of openpnp/openpnp
* **test_FNAL_teset20220719:** merging our "develop_FNAL_test20220630" branch with "test" branch which includes multi-shot bottom vision feature
* **test_FNAL_teset20220804:** merging our "develop_FNAL_test20220804" branch with "test" branch which includes multi-shot bottom vision feature, and Issues & Solutions
* **test:** maintained to be the same as "test" branch of openpnp/openpnp, currently includes multi-shot bottom vision feature

### Troubleshooting FAQ:
* **Configuration files:** If running .\openpnp.bat throws an error about .xml configuration files, go to "ppd-cap-ppd-137190/.openpnp2" directory. Under the "backups" directory, there are these directories:
  * 2022-..._openpnp_test
  * 2022-..._test_FNAL_test20220719
  * 2022-..._develop_FNAL_test20220630

  Go to the directory which matches the name of the branch you're working in. (Any of the develop* branches should work with the develop_FNAL_test20220630 configuration files.) Copy the four files inside and replace the same files in the top directory of .openpnp2. Run .\openpnp.bat again and this should fix the problem.