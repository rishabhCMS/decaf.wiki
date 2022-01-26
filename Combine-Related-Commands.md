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
c1.SaveAs("mt.pdf")
```` 