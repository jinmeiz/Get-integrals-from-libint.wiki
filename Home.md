# How to run it? #

1. Compile and install libint
2. Specify input file (molecule geometry) on line 89 in ints_2e.cc
3. Specify basis set on line 119 in ints_2e.cc
4. Specify file name for two-electron output on line 146 in ints_2e.cc
5. Do make and run ints_2e (eg. ./ints_2e h2o.xyz > h2o.out)

# Limitation #

1. Uncontracted STO-3G and cc-pVDZ only works for H and O atoms, but others can be manually added.
2. Bohr is default unit, but can be changed on line 278.