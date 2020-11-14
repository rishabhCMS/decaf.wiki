[runiyal@cmslpc132 crab]$ crab submit --config=testConfig.py --dryrun
Will use CRAB configuration file testConfig.py
Importing CMSSW configuration mc_NANO_2018.py
**************************************************************
b tagging needs to be run on uncorrected jets. Hence, the JECs
will first be undone for 'updatedPatJetsAK15WithPuppiDaughters' and then applied to
'updatedPatJetsTransientCorrectedAK15WithPuppiDaughters'.
**************************************************************
Finished importing CMSSW configuration mc_NANO_2018.py
Sending the request to the server at cmsweb.cern.ch
Success: Your task has been delivered to the prod CRAB3 server.
Waiting for task to be processed
Checking task status
Task status: NEW
Please wait...
Task status: UNKNOWN

Creating temporary directory for dry run sandbox in /tmp/tmpMaCjnm
Executing test, please wait...

Using EventAwareLumiBased splitting
Task consists of 795 jobs to process 19671910 events
The longest job will process 25283 events, with an estimated processing time of 833 minutes
The average job will process 24744 events, with an estimated processing time of 816 minutes
The shortest job will process 14960 events, with an estimated processing time of 493 minutes
The estimated memory requirement is 1399 MB

Timing quantities given below are ESTIMATES. Keep in mind that external factors
such as transient file-access delays can reduce estimate reliability.

For ~480 minute jobs, use:
Data.unitsPerJob = 14552
You will need to submit a new task
Data.totalUnits = 19671910

Dry run requested: task paused
To continue processing, use 'crab proceed'

Log file is /uscms_data/d3/runiyal/CMSSW_10_2_18/src/PhysicsTools/NanoTuples/crab/crab_projects_test/crab_dryrun_test/crab.log



python crab.py -p mc_NANO_2018.py -o /store/user/runiyal/nano2018 -t NanoTuples-2018 -i miniaod2018.txt  --send-external -s EventAwareLumiBased -n 20160 --work-area crab_projects_mc_new_2018 --dryrun

https://monit-grafana.cern.ch/d/cmsTMDetail/cms-task-monitoring-task-view?orgId=11&var-user=runiyal&var-task=201113_200807%3Aruniyal_crab_WJetsToLNu_Pt-50To100_TuneCP5_13TeV-amcatnloFXFX-pythia8&from=1605294487000&to=now

crab status -d crab_projects_mc_new_2018/crab_WJetsToLNu_Pt-50To100_TuneCP5_13TeV-amcatnloFXFX-pythia8

******************************************************************************************************

/WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8/RunIIAutumn18MiniAOD-102X_upgrade2018_realistic_v15-v1/MINIAODSIM

rm -rf crab_projects_test
crab submit --config=testConfig.py --dryrun

python crab.py -p mc_NANO_2018.py -o /store/user/runiyal/nano2018 -t NanoTuples-2018 -i miniaod2018.txt  --send-external -s EventAwareLumiBased -n 13540 --work-area crab_projects_mc_new_2018 --dryrun
crab status -d crab_projects_mc_new_2018/crab_WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8

https://monit-grafana.cern.ch/d/cmsTMDetail/cms-task-monitoring-task-view?orgId=11&var-user=runiyal&var-task=201114_141417%3Aruniyal_crab_WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8&from=1605359657000&to=now