Nov 6, 2020 friday condor Jobs sent for processor with btag weights, trigger weights and new histograms
> the output was not desirable with the btag and trigger weights added

Nov 8, 2020 Sunday: Condor Jobs submitted with only trigger weights and no btags
> still same plots,
> also noticed that the trigger SF were wrong, was using met SF for ele region 
> have to find out the trigger SF for muon region

Nov 8, 2020 Sunday: Condor Jobs submitted with btag deepCSV Medium ID and Trigger weight (for single ele triggers & met trigger weights for muons which is wrong) but removing CSEV weights
> the electron CR plots look decent
> the muon region sucks mostly due to met weights I was applying

Nov 9,2020 Monday: Condor Jobs submitted again with
1. btag SF deepCSV Medium ID
2. 2018 Single Electron SF
3. 2018 Single Muon SF
4. No CSEV Weights
> no change from the previous plots (muon regions look bad) bc the weights for Single muon were wrongly extracted

Nov 11, 2020 Wednesday: Condor Jobs submitted again with
1. btag SF deepFlav Medium ID
2. 2018 Single Electron SF
3. 2018 Single Muon SF
4. CSEV Weights added
> No much change from previous plots

Nov 12, 2020 Thursday: condor Jobs submitted again
1. btag SF deepFlav Medium ID
2. 2018 Single Electron SF
3. 2018 Single Muon SF
4. using loose lepton for delta R calculation
5. met.pT >=100
> no noticeable change

Nov 14, 2020 Saturday : condor Jobs submitted again
1. all the prev changes
2. added new sample for Wjet 50-100 and JetHT 0-70
3. gen level Wpt >100
> the data/MC raio improved overall 
> the region with muons is still terrible
> I have to look into this

Nov 17, 2020 Tuesday: Condor Jobs submitted again
1. same prev conditions
2. added Single muon datasets
> Data/MC looks ok for region with muons but there is a 20% offset

Nov 17, 2020 Tuesday: Condor Jobs submitted again
1. same prev condition
2. added Gjets dataset
3. applied filter for applying V+jets K-factors only to w+jets HT binned samples
4. removed btagg SF

error
````
concurrent.futures.process._RemoteTraceback:
"""
Traceback (most recent call last):
  File "/cvmfs/sft.cern.ch/lcg/releases/Python/3.6.5-f74f0/x86_64-centos7-gcc8-opt/lib/python3.6/concurrent/futures/process.py", line 175, in _process_worker
    r = call_item.fn(*call_item.args, **call_item.kwargs)
  File "/var/lib/condor/execute/dir_299391/site-packages/coffea/processor/executor.py", line 618, in _get_metadata
    raise e
  File "/var/lib/condor/execute/dir_299391/site-packages/coffea/processor/executor.py", line 595, in _get_metadata
    file = uproot.open(item.filename, xrootdsource=xrootdsource)
  File "/var/lib/condor/execute/dir_299391/site-packages/uproot/rootio.py", line 57, in open
    return xrootd(path, xrootdsource=xrootdsource, **options)
  File "/var/lib/condor/execute/dir_299391/site-packages/uproot/rootio.py", line 77, in xrootd
    return ROOTDirectory.read(openfcn(path), **options)
  File "/var/lib/condor/execute/dir_299391/site-packages/uproot/rootio.py", line 122, in read
    magic, fVersion = cursor.fields(source, ROOTDirectory._format1)
  File "/var/lib/condor/execute/dir_299391/site-packages/uproot/source/cursor.py", line 46, in fields
    return format.unpack(source.data(start, stop))
  File "/var/lib/condor/execute/dir_299391/site-packages/uproot/source/chunked.py", line 147, in data
    raise IndexError("indexes {0}:{1} are beyond the end of data source {2}".format(gstart + len(chunk), stop, repr(self.path)))
IndexError: indexes 0:8 are beyond the end of data source 'root://cmseos.fnal.gov//store/group/lpccoffea/coffeabeans/NanoAODv6/nano_2018/SingleMuon/NanoTuples-2018_Run2018A-17Sep2018-v2/191210_084411/0001\
/nano_1839.root'
````


Nov 29, 2020 Tuesday: Condor Jobs submitted again (failed bc of kisti update)
1. same settings as before
2. added k-factors only to Wjets JetHT
3. removed btagging SF
> slight improvements

Dec 6, 2020 Sunday: Condor Jobs submitted again
1. removed btag SF
2. same conditions as prev
3. fnaleos added infornt of files in 2018.json
>Muon channel got worse bc of mu trigg SF not applied

Dec 7, 2020 Monday: Condor Jobs submitted again:
1. same as before
2. just removed nohem jet condition
>Some jobs failed, Cancelled this entirey

Dec 9, 2020 Wednesday: condor jobs submiited
1. same as before
2. btagging corrections added
>Check these tomorrow

Dec 13, 2020 Wednesday: condor jobs submitted
1. btag
2. XS
3. k_factor selection only for jetHT
4. exclude jet ht events where wpt <100
> I think there is some problem with the btagging SF or the ttbar weights


Suggestions from MET+X meeting (Dec 15)

1. make plots for leading lepton eta, and phi before an after nohemjet
2. check XS with michal
3. after the nohemjet clarification see if the btag weights are implemented correctly
4. Check 2D plots for IS, iso, trig SF

Dec 22, 2020 Wednesday: condor jobs submitted with hem sele only on data in runB
1. btag
2. added new plots for leading lep eta and phi
3. hem (JET and MET )added
>terrible matching

Dec 23-28, 2020 Wednesday: condor jobs submitted 
1. no hem selection at all (terrible matching)dec 22
2. hem sel applied (non noticeable change with xs gen xs) dec 24
3 hel sel + changed XS of wjet wpt50-100 =3285 (non-noticeable change bcpf XS) dec 25
4. hem sel + new XS from xsgen analyzer + trigg sf from sunil (non-noticeable change bcpf XS) dec27
5. hem sel + new XS from xsgen analyzer + trigg sf from sunil + no btag (non-noticeable change bcpf XS) dec28
6. hem sel + new XS from xsgen analyzer + trigg sf from me + no btag + ols corrections file (non-noticeable but abe to reproduce electron channel) dec28
7. hem sel + new XS from xsgen analyzer + trigg sf from me + no btag + ols corrections file + hemmet removed  (slight improvement) dec29
8. hem sel + new XS from xsgen analyzer + trigg sf from sunil + no btag + ols corrections file + hemmet removed (still no change)dec30
9. using an old version of processor to check something
>check them tomorrow

new: git pull from here https://github.com/rishabhCMS/decaf/commit/1b5382723e1cb4e9f7a0ff8e335551c39393b6c4
https://github.com/rishabhCMS/decaf/blob/1b5382723e1cb4e9f7a0ff8e335551c39393b6c4/analysis/processors/leptonic_Nov6_V1.py
and reproduce



Jan 5,2020
ref this branch for changes
https://github.com/rishabhCMS/decaf/blob/8904884ffc7e6756b0993ee4813769bf7ebcac59/analysis/processors/leptonic_Nov6_V1.py

Jan 6, 2020
1. created a new branch Test-1
2. this has a Json file "_2018.json" which has corrupt root files reoved
3. a utility function call "validate.py" python validate.pt -f 2018.json for removing corrupt root files 
4. the processor has a new cut where delta_phi is now abs(delta_phi) 
5. old XS
>looks fine


Jan 8, 2020
1. created a new branch Test-1
2. this has a Json file "_2018.json" which has corrupt root files reoved
3. a utility function call "validate.py" python validate.pt -f 2018.json for removing corrupt root files 
4. the processor has a new cut where delta_phi is now abs(delta_phi) 
5. new XS, no pho sel removed no hem met sel removed
> better than previous


Jan 20, 2020
ref this branch Test-1
https://github.com/rishabhCMS/decaf/tree/fbe9c1c01c9044cc5e9ee147d8d619b19017258e/analysis/data/trigger_eff
as head now