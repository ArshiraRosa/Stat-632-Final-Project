# Stat-632-Final-Project


Process: 
1. Both preliminary pooled and seperate public/private schools were made. I selected just some basic variables so I expect changes to those sections. 
2. One set was done with Prinicipal component regression and one without, and the pooled group had one group with and without interaction terms
3. Each set included Multivariate Multiple Regression, then cross validation, bootstrapping, and robust regression was done.
4. In total there were 8 sets, Pooled + PCR + Interaction, Pooled + Interaction, Pooled + PCR, Pooled, Public + PCR, Public, Private + PCR, Private

Left to do in my section: 
1. Code cleanup
2. Actual data analysis, but I'll wait for variable selection to be finalized.
3. Data Visualization, which will wait because it is dependent on variable selection

Other Notes: 
1. US service schools were excluded, containing 5 different observations. This is because they constitute a different region, and because with such few observation they cannot be reasonably used as a predictor, especially as we are utilizing cross-validation. 
2. I also used a cleaned dataset, with about 100 or so variables, which makes it easier to find a specific variable. Some columns were also combined such as tuition, which were previously seperated in public and private sections. 
