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
> Data/MC loks ok for region with muons but there is a 20% offset

Nov 17, 2020 Tuesday: Condor Jobs submitted again
1. same prev condition
2. added Gjets dataset
3. applied filter for applying V+jets K-factors only to w+jets HT binned samples
4. removed btagg SF