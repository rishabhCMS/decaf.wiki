## Latest

- [ ] 2016 WJets low pt samples (0-50, 50-100) jet HT 70-100 [location: /eos/uscms/user/runiyal/nano2016]

- [ ] Calculate cross-sections for these samples

- [ ] 2018 Wjets low pT samples (50-100) [Location: /eos/uscms/user/runiyal/nano2018]


*****************************************************************************************************

- [x] **Add trigger weights**

- [x] **~Add BTag SF (DeepCSV)~** **Changed to DeepFlav in order to be consistent**

- [x] **Add histogram for yield** (I will extract these numbers from the histograms)

- [x] ****Add Histograms**** 

- [x] **Add new samples**

    - [x] **Wjets W pT 50 100 GeV**
    - [x] *calculate cross section (I slacked and used xsdb xross-sections)
    > /WJetsToLNu_Pt-50To100_TuneCP5_13TeV-amcatnloFXFX-pythia8/RunIIAutumn18MiniAOD-102X_upgrade2018_realistic_v15-v1/MINIAODSIM

    - [x] **Jet HT 70-100 GeV**
    - [x] *calculate cross section (I slacked and used xsdb xross-sections)
    > /WJetsToLNu_HT-70To100_TuneCP5_13TeV-madgraphMLM-pythia8/RunIIAutumn18MiniAOD-102X_upgrade2018_realistic_v15-v1/MINIAODSIM


**Suggestions from Nov 10 [presentation](https://docs.google.com/presentation/d/1sRKt4JR3xH7BdR0OJMz7qIA0pbyt0-x06vpmyXfnkyg/edit?usp=sharing)**


> - [x] Single muon trigger weights for ISoMu24

> - [x] change B-tagging deepCSV to deepFlavor Medium id

- [ ] apply cut for mT bw 100-310

- [x] Yield table for contribution of each process in each control region 


**Suggestion from CUAHEP meeting on November 12**

- [x] Make Histograms of the Scale Factors for events weights applied 

> - [x] Muons (because muons plots are not looking great


**Suggestions from Doug on Nov 17**

- [x] Check the corrections applied

- [x] Check the plot for MET excess at low met

- [x] reco, trigger and iso SF

- [x] also include overflow bins in yield tables 

- [x] calculate the cross-sections using xsec analyzer


**Suggestions from Doug, michael, matteo on Nov 24**

- [x] remove btag sf

- [x] do not add k-factors to Wjets p binned samples

- [x] why the Z+jets donot show up in the plots? (included in QCD) 

- [x] Kfactors are only need for LO HT binned W/Z+jets samples

- [ ] Coarse Binning for m_T (25 -> 50 GeV)

- [ ] Get event by event weights for that bin (300GeV) mT


**Suggestions from Doug, michael, matteo on Dec 1**

- [ ] add btag SF with new tagger (some problems with this implementation)

- [x] calculate XS for the new datasets you added [xs calculation](https://github.com/rishabhCMS/MonoTop-Leptonic/tree/master/WJetsLowPt_Ex#calculate-the-cross-setion-of-the-miniaod-samples-for-you-generated-the-nanoaod)

- [ ] somethings fishy in the mt plot


**failed jobs from Dec7**

- re-run some failed jobs

`python run_condor.py --processor=lep_monotop_v1_2018 --metadata=2018 --dataset=EGamma____18_ --cluster=kisti`

- [x] EGamma____18__9879172_0.stderr (already running)

- [x] EGamma____289__9879443_0.stderr

- [x] EGamma____23__9879177_0.stderr

- [x] EGamma____4__9879158_0.stderr

- [x] DYJetsToLL_M-50_HT-200to400_TuneCP5_PSweights_13TeV-madgraphMLM-pythia8____3__9880839_0.stderr

### Suggestions from MET+X meeting (Dec 15)

- [x] make plots for leading lepton eta, and phi before an after nohemjet 
>after HEM jet done
> before hemjet not done

- [x] check XS with michal
- [x] after the nohemjet clarification see if the btag weights are implemented correctly
- [ ] Check 2D plots for IS, iso, trig SF


### Suggestions from MET+X meeting (Jan 12) [at this point the plots agree with Michael]

- the delta_r(loose e, leading jet) in the range (0,1.7) looks very bad.
>happens to be signal region

> may occur bc of the fake electrons (not sure of the source)

> What is soft b?

>

- [x] plot before and after for kinematic variable (pt,eta, phi) with the delta_r(leading jet, lepton) <1.7

- [ ] met phi oscillations (suggestion from Michael)

> mT SHAPE DISTRIBUTION IS BADLY MODELED

> CURRENTLY USING pfMET, MIGHT CONSIDER PUPPI MET IF THE DELTA_R MISMATCH IS SOLVED

> here is the link to the MET Phi corrections: https://twiki.cern.ch/twiki/bin/viewauth/CMS/MissingETRun2Corrections#xy_Shift_Correction_MET_phi_modu
The things under the first bullet point should be the relevant ones

> As far as I can see one only needs the original MET object, the run number and the year and some flags. I think this should all be available in NanoAOD. The only thing where I'm not sure is the number of primary vertices, but naively I would expect this to be present as well since It's a common variable to check the pileup reweighting for example

- [x] while plotting also plot overflow bins

- [x] SingleMuon datasets some files are corrupt


### Suggestions from MET+X meeting (Feb 2)

- [x] Calculate Signal Efficiency for IsoMu24 and Mu50 for the following samples

> (2000,150),(2000,500),(1495, 750) 

### Suggestions from Technical Chat meeting (Feb 16)

- [x] instead of Nosel: use the events containing muons coming from w and t

- [x] also, calculate the trigger efficiency for (Mu50 or IsoMu24)

### Suggestions from Technical Chat meeting (March 2)

- [ ] Use Tag and probe to find SF for IsoMu24orMu50 Single Muon Triggers


### Suggestions from Technical Chat meeting (March 9)

- [ ] Calculate Efficencies for Single Electron Trigger

presentation which needs comments

https://docs.google.com/presentation/d/1mPXGVN2ObPNWaOcY7R6eN0LfQTYtYfn7CvT-5l9Yuys/edit?usp=sharing

- [ ] look for comments in the slides

### Comments from Min and Jan about the Spark tnp

- [ ] Why are we not moving to UL?

- [ ] Are we using tuneP in our analysis?

- [ ] TnP trees for 2018 are produced using beta version of the Muon POG nTupler so, it will take a few weeks to make them available with all the branches