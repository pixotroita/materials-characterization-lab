# Project plan

Question: How can I go from a crystal structure or a spectrum to a conclusion about a material, and how much uncertainty is involved in that step?

I am using TiO2 as the main example because anatase and rutile have the same composition but different structures and properties. I want to understand what each technique can tell me, what it cannot tell me, and where my own choices affect the result.

- [ ] Session 0: set up the repository, write the first version of the README, check Python, Jupyter and Git, and make the first commit.
- [ ] Sessions 1-2: compare anatase and rutile with XRD. I will load public crystal structures with pymatgen, simulate their diffraction patterns, identify the main peaks and explain why two forms of TiO2 give different patterns.
- [ ] Sessions 3-4: use UV-Vis data and a Tauc plot to estimate an optical band gap. I will also check how much the result changes when I choose a different fitting range.
- [ ] Session 5: analyse a Raman spectrum, fit one or two peaks with SciPy, and use the residuals to check whether the fit is actually good.
- [ ] Session 6: review the three notebooks, finish the README, write what I learned and check that I can explain XRD, Tauc plots and Raman peak fitting in my own words.