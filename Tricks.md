## 1. KISTI doesn't support HTTPS github push

[link](https://docs.github.com/en/free-pro-team@latest/github/using-git/changing-a-remotes-url)

````console
$ git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
$ git remote -v
# Verify new remote URL
> origin  git@github.com:USERNAME/REPOSITORY.git (fetch)
> origin  git@github.com:USERNAME/REPOSITORY.git (push)
````

## 2. Plotting a 2d hist in root
````console
f1 = ROOT.TFile.Open('../data/trigger_eff/EfficienciesAndSF_2018Data_AfterMuonHLTUpdate.root')
h = f1.Get('IsoMu24_PtEtaBins/pt_abseta_ratio')
c1 = ROOT.TCanvas()
h.Draw('colz')
c1.Print('sf_mu.png')
````

## 3. Plotting a 2d hist in root
````console
f1 = ROOT.TFile.Open('../data/trigger_eff/EfficienciesAndSF_2018Data_AfterMuonHLTUpdate.root')
h = f1.Get('grSF1D_0')
c1 = ROOT.TCanvas()
h.Draw('A*') # for TGraphErrors
c1.Print('sf_mu.png')
````

## 4. create gif using gifsicle
````console
convert test1.png test1.gif # conver image to gif
gifsicle --delay=50 *.gif --loopcount=infinite --output OUT.gif

FILES=*.png
for i in $FILES; do convert $i $i.gif; rm $i; done
````

## 5. Stop a jupyter NB Port

````console
#to stop port 8080
jupyter notebook stop 8080
````

## 6. change file names

````console
rename  's/.txt/.jersf.txt/' *
rename  's/<what you want to replace>/<with you want to replace>/' *
````