(scratch notes for now until more proper comparison)

```
(mapping) [staniewi@aurora fringe_hawaii]$ echo $OMP_NUM_THREADS
16
(mapping) [staniewi@aurora fringe_hawaii]$ time sequential.py -i t087_185682_iw2 -s 15 -o Sequential -w nmap/nmap -b slc_stack.vrt -x 11 -y 5 &> run.log

real    119m23.479s
user    659m15.847s
sys     1033m40.244s
```






```
(mapping) [staniewi@aurora dolphin_sequential3]$ dolphin runconfig.yaml --debug
[11/16 17:15:23] [INFO s1_disp_stack.py] Skipping creating VRT to SLC stack /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/slc_stack.vrt
[11/16 17:15:23] [INFO s1_disp_stack.py] Skipping existing amplitude dispersion file /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/PS/amp_dispersion
[11/16 17:15:23] [INFO s1_disp_stack.py] Skipping making existing PS file /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/PS/ps_pixels
[11/16 17:15:23] [INFO s1_disp_stack.py] Skipping making existing NMAP file /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/nmap/nmap
[11/16 17:15:23] [INFO s1_disp_stack.py] Running sequential EMI step in /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/linked_phase
...
...
[11/16 17:22:40] [INFO sequential.py] Compensating /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/linked_phase/20180210_20180616/t087_185682_iw2_20180210_VV.slc.tif with /u/aurora-r0/staniewi/dev/dolphin-testing/dolphin_sequential3/scratch/linked_phase/adjustments/compressed_20180210_20180616.slc.tif
```
([11/16 17:15:23] -> [11/16 17:22:40] = 7 minutes)



