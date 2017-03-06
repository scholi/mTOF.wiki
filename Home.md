Welcome to the mTOF wiki!

For informations about the ITM,ITA and ITS file format please refer to the github of [pyTOF](https://github.com/scholi/pyTOF)

#How to use this script?
## ITA files
`A = ITA(filename);`

`A.Peak`

A.Peak will display you a list of the peaks. The first column is the channel ID which is taken by getImageById. The three last columns are the center, lower and upper mass of the peak.

###Retrieve Image by Peak Name
`[I,ch] = A.getAddedImageByName('Au');`

`ch % <- show the peaks that will be summed in the image`

`vmin = min(I(:));`

`vmax = max(I(:));`

`imshow(I,[vmin,vmax])`

Be careful the getImageSumByName will find take your argument as a regexp. This means that looking at 'Au' might sum the peaks 'Au-', 'AuO-', 'AuO_2-', 'AuTi-', 'AuTiO-','AuTiO_2-', etc... If you want only the peak Au and have no idea what a regexp is, just use '^Au-$' ('^' means the beginning of the line and '$' the end). You can get a very good selectivity like all Gold peaks without Titanium with '^[^(Ti)]*Au[^(Ti)]*$'

#### Scans
The function getAddedImageByName uses the sum of all the scans. You can retrieve the sum of spcific scans as follow:
`[I,ch] = A.getImageSumByName('Au',10:A.Nscan-1);`

Please note that the scan id start by 0 and thus finish by the variable Nscan-1.

### Retrieve Image by Mass List
`[I,ch] = A.getAddedImageByMass([197]); % Au peak for all scans`

`[I,ch] = A.getImageSumByMass([197],10:A.Nscan-1); % Au peaks skipping the first 10 scans`

## ITS files
`filename = 'Path to your ITS file';`

`S = ITS(filename);`

`[masses,Data] = S.getSpectra(0); % retrieve the first spectrum in the file`

`plot(masses,Data) % plot the Intensity vs the masses`