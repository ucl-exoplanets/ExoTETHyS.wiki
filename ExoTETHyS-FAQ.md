We report here the answers to some of the frequently asked questions from the users of ExoTETHyS.  
If you cannot find the answer to your question, do not hesitate to raise an issue or to contact by e-mail giuseppe.morello.11@ucl.ac.uk.

### There are many available stellar models grids. Which one should I use?
The answer depends mainly on the wavelength range of interest, and on the stellar temperatures.   
For JWST and Ariel calculations, we recommend using Phoenix_2012_13 and Phoenix_drift_2012 as they are the most modern grids covering the infrared wavelengths. In particular, Phoenix_2012_13 contains model spectra of stars with effective temperatures between 3000 K and 10000 K, while Phoenix_drift_2012 is for M dwarfs with temperatures between 1500 K and 3000 K. Phoenix_2018 is more up to date, but it covers up to 2.6 micron.  
The Atlas_2000 grid has the broadest coverage in wavelength and stellar parameters, albeit using ancient physical inputs and plane-parallel geometry. We recommend using Atlas_2000 only for stellar temperatures and/or wavelengths not covered by other grids. Note that the Phoenix models should be preferred even for stars with non-solar metallicity, despite all Phoenix models have been calculated with solar metallicity.  
The Stagger_2015 relies on fully 3D hydrodynamic models, but it only contains spectra between 0.2 and 1 micron for stars with effective temperatures between 4000 K and 7000 K.


| Stellar Models Grids | Geometry | Range T_eff (K) | Range log(g) | Range [M/H] | Range Lambda (micron) | References |
| -------------------- | :-------: |:------------:| :------------: | :------------: | :------------: | :--------: |
| <small> Phoenix_2012_13 </small> | <small> S1 </small> | <small> 3000 - 10000 </small> | <small> 0.0 - 6.0 </small> | <small> 0.0 </small> | <small> 0.25 - 10 </small> | <small> Claret et al. [2012](https://www.aanda.org/articles/aa/pdf/2012/10/aa19849-12.pdf) , [2013](https://www.aanda.org/articles/aa/pdf/2013/04/aa20942-12.pdf) </small> |


### I have got an error ending with `urllib.error.ContentTooShortError: <urlopen error retrieval incomplete: got only number1 out of number2 bytes>`. Why did it happen?
The run failed to download a file from the online database. It was the latest file for which it appeared the message `Downloading...  filename.pickle`.
You should remove this file from your local database using the subpackage [manage_database](../blob/master/user_manuals/manage_database_manual.adoc), then try to repeat the same run. If the problem persists, most likely due to poor internet connection or some security settings, you can ask the models that you need by e-mail giuseppe.morello.11@ucl.ac.uk.

### I have got an error ending with `_pickle.UnpicklingError: pickle data was truncated`. Why did it happen?
One of the files in your local database is corrupted, most likely because of issues during its download during a previous run. It is the latest file for which it appeared the message `File already here...  filename.pickle`. You should remove this file from the database using the subpackage [manage_database](../blob/master/user_manuals/manage_database_manual.adoc), then try to repeat the same run.







