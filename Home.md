Welcome to the mTOF wiki!

For informations about the ITM,ITA and ITS file format please refer to the github of [pyTOF](https://github.com/scholi/pyTOF)

##How to use this script?
`A = ITA(filename)`

`A.Peaks % <- will display you a list of the peaks. The first column is the channel ID which is taken by getImageById. The three last columns are the center, lower and upper mass of the peak.`

`[I,ch] = A.getImageSumByName('Au');`

`ch % <- show the peaks that will be summed in the image`

`vmin = min(I(:));`

`vmax = max(I(:));`

`imshow(I,[vmin,vmax])`

Be careful the getImageSumByName will find take your argument as a regexp. This means that looking at 'Au' might sum the peaks 'Au-', 'AuO-', 'AuO_2-', 'AuTi-', 'AuTiO-','AuTiO_2-', etc... If you want only the peak Au and have no idea what a regexp is, just use '^Au-$' ('^' means the beginning of the line and '$' the end). You can get a very good selectivity like all Gold peaks without Titanium with '^[^(Ti)]*Au[^(Ti)]*$'
