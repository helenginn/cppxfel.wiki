# Dataset

The "strong anomalous" dataset from SACLA. The dataset was indexed by DirAx and integrated by CrystFEL 0.6.1. I took first 5000 indexed lattices and imported orientation matrices and intensities to cppxfel.

# Input
```
#FAST_MERGE ON
MAXIMUM_CYCLES 6
MINIMUM_REFLECTION_CUTOFF 30

PARTIALITY_CUTOFF 0.05

INITIAL_CORRELATION_THRESHOLD 0.6
CORRELATION_THRESHOLD 0.8

#CORRELATION_REJECTION OFF

MERGE_ANOMALOUS ON
#BINARY_PARTIALITY ON
#APPLY_UNREFINED_PARTIALITY ON

STEP_SIZE_ORIENTATION 0.01
#INITIAL_WAVELENGTH 1.246
#INITIAL_RLP_SIZE 0.0003

#OUTLIER_REJECTION_SIGMA 3
# default 1.8
#OUTLIER_REJECTION OFF

RECALCULATE_WAVELENGTHS ON
OUTPUT_DIRECTORY testX

#APPLY_UNREFINED_PARTIALITY ON
```

# Comparison
ANODE peak heights for the major site at cycle-3

CrystFEL process_hkl --scale  2,000 images, **10.37** sigma  
CrystFEL process_hkl --scale  3,000 images, **17.14** sigma  
CrystFEL process_hkl --scale  5,000 images, **25.12** sigma  
CrystFEL process_hkl --scale 12,000 images, **40.60** sigma  
test1 PART_CORR 0.05, RECALC_WAVE ON, **36.27** sigma  
test2 PART_CORR 0.05, RECALC_WAVE ON, OUT_REJECT OFF, **41.67** sigma  
test3 PART_CORR 0.05, RECALC_WAVE ON, OUT_REJECT_SIG 3, **40.73** sigma  
test4 PART_CORR 0.05, RECALC_WAVE ON, OUT_REJECT OFF, CORR_REJECT OFF, **41.19** sigma  
test5 PART_CORR 0.05, INIT_WAVE 1.246, OUT_REJECT OFF, **33.08** sigma   
test6 PART_CORR 0.05, RECALC_WAVE ON, OUT_REJECT OFF, BIN_PART ON, **34.37** sigma  
test7 PART_CORR 0.20, RECALC_WAVE ON, OUT_REJECT OFF, BIN_PART ON, **34.01** sigma  
test8 PART_CORR 0.20, RECALC_WAVE ON, OUT_REJECT OFF, sigma **38.28** sigma  
test9 same as test2, but IMAGE_LIMIT 3000 (minimum SAD-able number by CrystFEL), **32.73** sigma, 27.32 sigma after MERGE, **SOLVED**  
test10 same as test2, but IMAGE_LIMIT 2000 (SAD impossible by CrystFEL), **24.34** sigma, 20.39 sigma after MERGE, **sites not found**  
test11 same as test9, but with DEFAULT_TARGET_FUNCTION 11,  **32.09** sigma, 26.07 sigma after MERGE  
test12 same as test10, but with DEFAULT_TARGET_FUNCTION 11,  **23.73** sigma, 19.28 sigma after MERGE  

# Overfitting?

Why are peak heights lower after MERGE?

test9 cycle-3 32.73 sigma, cycle-5 32.80 sigma  
test10 cycle-3 24.34 sigma, cycle-5 24.33 sigma

So, overfitting was not the problem! MERGE did something wrong. Maybe SIGMA is too high?

# Resetting sigma to 1.0

Set all sigmas in sca files to 1.0 by the following script.

```ruby
3.times do # skip headers
  print gets
end

while (s = gets) do
  s[20..27] = "     1.0"
  if s.length > 29
    s[36..43] = "     1.0"
  end

  print s
end
```

test9 cycle-5 32.80 sigma => 34.05 sigma after reset  
test9 merged  27.32 sigma => 29.52 sigma after reset