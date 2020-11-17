## 1. a. adding new samples to to be processed in crab

******************************************************************************************************
**`/WJetsToLNu_Pt-50To100_TuneCP5_13TeV-amcatnloFXFX-pythia8/RunIIAutumn18MiniAOD-102X_upgrade2018_realistic_v15-v1/MINIAODSIM`**
******************************************************************************************************

in the testConfig.py edit the name of the dataset

in the miniaod2018.txt add the name of the dataset

````python
crab submit --config=testConfig.py --dryrun
#get the value of n from this and use as a -n argument 
#Data.unitsPerJob = 20160

python crab.py -p mc_NANO_2018.py -o /store/user/runiyal/nano2018 -t NanoTuples-2018 -i miniaod2018.txt  --send-external -s EventAwareLumiBased -n 20160 --work-area crab_projects_mc_new_2018 --dryrun

https://monit-grafana.cern.ch/d/cmsTMDetail/cms-task-monitoring-task-view?orgId=11&var-user=runiyal&var-task=201113_200807%3Aruniyal_crab_WJetsToLNu_Pt-50To100_TuneCP5_13TeV-amcatnloFXFX-pythia8&from=1605294487000&to=now

crab status -d crab_projects_mc_new_2018/crab_WJetsToLNu_Pt-50To100_TuneCP5_13TeV-amcatnloFXFX-pythia8
````
## 1. b. Calculating cross-section for this process


## 2. a. adding new samples (Jet HT 70-100 GeV) to to be processed in crab
******************************************************************************************************
**`/WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8/RunIIAutumn18MiniAOD-102X_upgrade2018_realistic_v15-v1/MINIAODSIM`**
******************************************************************************************************
`rm -rf crab_projects_test`

in the testConfig.py edit the name of the dataset

in the miniaod2018.txt add the name of the dataset
````python
crab submit --config=testConfig.py --dryrun
#get the value of n from this and use as a -n argument 
#Data.unitsPerJob = 13540
python crab.py -p mc_NANO_2018.py -o /store/user/runiyal/nano2018 -t NanoTuples-2018 -i miniaod2018.txt  --send-external -s EventAwareLumiBased -n 13540 --work-area crab_projects_mc_new_2018 --dryrun
crab status -d crab_projects_mc_new_2018/crab_WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8

https://monit-grafana.cern.ch/d/cmsTMDetail/cms-task-monitoring-task-view?orgId=11&var-user=runiyal&var-task=201114_141417%3Aruniyal_crab_WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8&from=1605359657000&to=now
````

## 2. b. Calculating cross-section

## 3. Datasets and Trigger [info](https://docs.google.com/spreadsheets/d/1bII_92pCrgk20A9FMIIHsOsYYj3f-lLjsoRkP_ZNQW4/edit#gid=1040120160)

## 4. SingleMuon datasets

python crab.py -p data_NANO_2018ABC.py -o /store/user/runiyal/nano2018 -t NanoTuples-2018 -i miniaod2018ABC_muon.txt  --send-external -s EventAwareLumiBased -n 16389 --work-area crab_projects_data_2018 -j Cert_314472-325175_13TeV_17SeptEarlyReReco2018ABC_PromptEraD_Collisions18_JSON.txt --dryrun