# Comments and Fork Documentation

### Validation/Geometry/test/MaterialBudget.py does not extract the content from TH2F "x_vs_z_vs_R" 

Reproduce by running:

```
cd Validation/Geometry/python
cmsRun single_neutrino_cfg.py 
mv single_neutrino_random.root ../test/ && cd ../test/
cmsRun runP_Tracker_cfg.py
mkdir Images && mkdir Figures 
python MaterialBudget.py -s -d Tracker
```

```
From plot_utils.py
'x_vs_z_vs_R', Plot_params(60, 'z [mm]', 'R [mm]', 0., 0., 0., 0., '1/X_{0}', 1, 0.00001, 0.01, 1, 0)
```
The comparison can be made by using `TBrowser` to see the output of `TH2F` id: `60` on `matbdg_Tracker.root` and the created file located at `Images/Tracker_x_vs_z_vs_R_bw.png`