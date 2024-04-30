In order to verify and ensure the code is working as anticipated, three tests were performed. They are described in this section of the Wiki to also give further guidance as to usage of the code. The first test involved insuring that the code can properly read the anticipated file formats and has the same output for two separate file formats with the same data. This is essentially also a test of the first step of the code. In order to do this, two files were input into the initial Reading_in step: a fits file as well as a .csv file both containing the exact same wavelength and flux data.
We give the two outputs:
<img width="630" alt="Screenshot 2024-04-30 at 12 47 39 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/e32405ec-cfc5-4e93-ac4c-4ecaf200f094">
<img width="627" alt="Screenshot 2024-04-30 at 12 49 08 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/5159521d-1fb4-4f4b-8cec-e0eef1629152">



Both results give essentially identical values(bar numerical differences) and are properly read in. We thus conclude the first test.
The second test involved generating a set of gaussian and lorentzian data and ensuring the code does a proper full fit through MCMC using it's generated guess. We first generate a gaussian and get the following fit which verifies that our initial checks work correctly:

<img width="625" alt="Screenshot 2024-04-30 at 1 49 56 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/36caf10e-6295-4186-9f43-2783dc0d9887">

<img width="631" alt="Screenshot 2024-04-30 at 1 50 01 PM" src="https://github.com/18rway/MCMC-spectra/assets/66430731/ab70ad20-0a19-4c8e-ab63-a0f8840d805c">
