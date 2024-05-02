In order to verify and ensure the code is working as anticipated, three tests were performed. They are described in this section of the Wiki to also give further guidance as to usage of the code. The first test involved insuring that the code can properly read the anticipated file formats and has the same output for two separate file formats with the same data. This is essentially also a test of the first step of the code. In order to do this, two files were input into the initial Reading_in step: a fits file as well as a .csv file both containing the exact same wavelength and flux data.
We give the two outputs:
<img width="630" alt="Screenshot 2024-04-30 at 12 47 39 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/e32405ec-cfc5-4e93-ac4c-4ecaf200f094">
<img width="627" alt="Screenshot 2024-04-30 at 12 49 08 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/5159521d-1fb4-4f4b-8cec-e0eef1629152">



Both results give essentially identical values(bar numerical differences) and are properly read in. We thus conclude the first test.
The second test involved generating a set of gaussian and lorentzian data and ensuring the code does a proper full fit through MCMC using it's generated guess. We first generate a lorentzian with a height and width of 1 centered at 0 and start with the Reading_in step. The code finds the correct guess, so we use this and proceed to the Fitting_functions.py step. Running our MCMC chains with our generated guess, we obtain the following results:
<img width="748" alt="Screenshot 2024-05-01 at 8 42 00 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/bc7f46ef-a1c6-4dd7-922f-35843bbdcb9d">
<img width="622" alt="Screenshot 2024-05-01 at 8 42 08 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/3bb49155-de76-439f-b07c-a38323fa48b6">

We see clearly that the code has found the correct parameters(with good corner plots output) and thus is working as expected. We double check by inputting a two-gaussian with the same standard deviation(10) and different centers/amplitudes. Running the usual twop-step process and using our least squares output from step 1 as the guess in step 2, we achieve the following: 
 
<img width="624" alt="Screenshot 2024-05-01 at 9 00 25 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/73aba9f0-87b7-42f4-a93f-7a9e9005cb27">

<img width="792" alt="Screenshot 2024-05-01 at 9 00 18 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/c930f6b2-6b84-4058-9b87-b3e15106dd97">

We thus move to the third test having fully verified that the code works as expected. In this more broad test, we see how our code does when compared with standard scipy least_sq.




