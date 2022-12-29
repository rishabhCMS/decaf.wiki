# 0. Opening a generic rooWorkspace
````console
root -l
TFile *file = TFile::Open("workspace_part2.root");
file->ls();
# get the name of the workspace with the previous command

RooWorkspace *wspace = (RooWorkspace*) file->Get("w"); #here w is the name of the workspace

# print the workspace
wspace->Print("v");
````


# 1. Opening a RooWorkspace

````console
root -l ControlRegionModel.root
ControlRegionModel->Print()
ControlRegionModel->pdf("ControlRegionModel_simPdf")->Print("v")
ControlRegionModel->var("mT")->Print()
````

https://cms-analysis.github.io/HiggsAnalysis-CombinedLimit/part5/roofit/

# 2. Trying to plot something from RooWorkSpace

````console
TFile *file = TFile::Open("ControlRegionModel.root");
RooWorkspace *wspace = (RooWorkspace*) file->Get("ControlRegionModel");
wspace->Print("v");
RooDataHist *monotop_data = (RooDataHist*) wspace->data("wjete_data_obs");
RooRealVar *mT_mass = (RooRealVar*) wspace->var("mT");
plot = mT_mass->frame();
monotop_data->plotOn(plot,RooFit::Binning(10));
plot->Draw();
#throws some error and instead saves the canvas as c1
c1->Update();
c1->Draw();
c1->SaveAs("mt.pdf")
```` 

# 3. Plotting multiple variables from the workspace

````console
TFile *file = TFile::Open("ControlRegionModel.root");
RooWorkspace *wspace = (RooWorkspace*) file->Get("ControlRegionModel");
wspace->Print("v");
RooDataHist *monotop_wjete_MC = (RooDataHist*) wspace->data("wjete_wjetsMC");
RooDataHist *monotop_wjete_btagup_MC = (RooDataHist*) wspace->data("wjete_wjetsMC_btag2018Up");
RooDataHist *monotop_wjete_btagdo_MC = (RooDataHist*) wspace->data("wjete_wjetsMC_btag2018Down");
RooRealVar *mT_mass = (RooRealVar*) wspace->var("mT");
plot = mT_mass->frame();
monotop_wjete_MC->plotOn(plot,RooFit::Binning(20));
monotop_wjete_btagup_MC->plotOn(plot,RooFit::Binning(20), RooFit::LineColor(kGreen));
monotop_wjete_btagdo_MC->plotOn(plot,RooFit::Binning(20), RooFit::LineColor(kBlue));
plot->Draw();
c1->Update();
c1->Draw();
c1.SaveAs("mt.pdf")
c1->SaveAs("mt.pdf")
````

# 4. inspecting a RootTDirectory()
````console
root -l
TFile *f = TFile::Open("datacard_part2.shapes.root");
TDirectory *f2 = (TDirectory*)f->Get("signal_region;1");
f2->cd();
.ls
````

# 5. Commands on Lxplus for combined limits
````console
##on kisti for model making
 python models/Leptonic_UL_ttbare.py -y 2018 -f UL_lep_monotop_v1_test_2018 
#push changes to git repo
#pull changes in lxplus decaf repo

#at lxplus
cd /afs/cern.ch/work/r/runiyal/combine/
export SCRAM_ARCH=slc7_amd64_gcc700
cd CMSSW_10_2_13/src
cmsenv

cd decaf/analysis
python render.py -m test_ttbare.2018
cd datacards/test2018
text2workspace.py ttbare.txt  -o workspace.root
##s+b fit diagnostics
combine -M FitDiagnostics workspace.root  -t -1 --expectSignal 1 --minos=all --cminDefaultMinimizerStrategy 0 --forceRecreateNLL
## diffNuisances
python ../../../../HiggsAnalysis/CombinedLimit/test/diffNuisances.py fitDiagnostics.root --all
## b-only fit diagnostics
combine -M FitDiagnostics workspace.root  -t -1 --expectSignal 0 --minos=all --cminDefaultMinimizerStrategy 0 --forceRecreateNLL
## diffNuisances
python ../../../../HiggsAnalysis/CombinedLimit/test/diffNuisances.py fitDiagnostics.root --all

#plot pulls
python ../../../../HiggsAnalysis/CombinedLimit//test/diffNuisances.py fitDiagnostics.root --sortBy=impact -g Plot_2018.root --all
````

https://gist.github.com/stwunsch/19b6f1daf56c9f59b204ccba402d2d18

# 6. Commands on Lxplus for plotting pulls
```` console
root [0] const char* ext = "png";
root [1] TFile* f1 = TFile::Open("Plot_2018.root");
root [2] TCanvas* nuisances = (TCanvas*)f1->Get("nuisances");
root [3] TH1F* h = (TH1F*)nuisances->GetPrimitive("prefit_nuisancs");
root [4] h->SetTitle("2018 Pulls");
root [5] nuisances->Print();

````console
combine -M FitDiagnostics workspace.root --expectSignal 0 --minos=all --cminDefaultMinimizerStrategy 0 --forceRecreateNLL
python ../../macros/diffNuisances.py fitDiagnostics.root  -g Plot_asimov.root --all

````

````console
combineCards.py ttbare2018.txt ttbarm2018.txt wjetm2018.txt wjete2018.txt ttbare2017.txt ttbarm2017.txt wjete2017.txt wjetm2017.txt wjete2016postVFP.txt wjetm2016postVFP.txt ttbarm2016postVFP.txt ttbare2016postVFP.txt wjete2016preVFP.txt wjetm2016preVFP.txt ttbarm2016preVFP.txt ttbare2016preVFP.txt > combined.txt


combine -M AsymptoticLimits workspace.root -m 125 --run expected --expectSignal 1


python model_rendering.py -y 2018 -c sig # for rendering all sig 
python model_rendering.py -y 2018 -c bkg # for redeing all bkg


python merge_sig_models.py -y 2018 # for signal only
python combine_commands.py -y 2018 # for running combine asymptotic limits for all signal samples 
python merge_total_signal.py # for merging 2018,17,16 into total_signal folder
python combine_total.py for all combined

python limit.py --era all_years --extrapolate True  #plot limits

#prefits and postfits
````console
python script_prefit_postfit.py -f 2018
python script_prefit_postfit.py -f 2017
python script_prefit_postfit.py -f 2016preVFP
python script_prefit_postfit.py -f 2016postVFP
````
#impacts and pull pdf
````console
combineTool.py -M Impacts -d workspace.root -m 200 --rMin -1 --rMax 2 --robustFit 1 --doInitialFit -t -1 --expectSignal 0
combineTool.py -M Impacts -d workspace.root -m 200 --rMin -1 --rMax 2 --robustFit 1 --doFits -t -1 --expectSignal 0
combineTool.py -M Impacts -d workspace.root -m 200 --rMin -1 --rMax 2 --robustFit 1 --output impacts.json -t -1 --expectSignal 0
plotImpacts.py -i impacts.json -o impacts_asimov
````

# prefit postfit
````console
cd ../Mphi-2000_Mchi-500.2016preVFP
combineCards.py sre2016preVFPMphi-2000-Mchi-500.txt srm2016preVFPMphi-2000-Mchi-500.txt > combined.txt

text2workspace.py combined.txt -o workspace.root


combine -M FitDiagnostics workspace.root -m 200 --rMin -1 --rMax 2 --saveShapes --saveWithUncertainties --minos=all --cminDefaultMinimizerStrategy 0 --forceRecreateNLL

#for S+B fit 
combine -M FitDiagnostics workspace.root --expectSignal 1 --minos=all --cminDefaultMinimizerStrategy 0 --forceRecreateNLL


PostFitShapesFromWorkspace -w workspace.root -d combined.txt -f fitDiagnostics.root:fit_s --postfit --sampling --samples 300 --skip-proc-errs -o outputfile.root

#for B-only fit 
combine -M FitDiagnostics workspace.root --expectSignal 0 --minos=all --cminDefaultMinimizerStrategy 0 --forceRecreateNLL

PostFitShapesFromWorkspace -w workspace.root -d combined.txt -f fitDiagnostics.root:fit_b --postfit --sampling --samples 300 --skip-proc-errs -o outputfile.root

````