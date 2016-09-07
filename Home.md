Welcome to the mTOF wiki!

For informations about the ITM,ITA and ITS file format please refer to the github of [pyTOF](https://github.com/scholi/pyTOF)

##How to use this script?
> A = ITA(filename)
> A.getPeaks() % <- will display you a list of the peaks. The first column is the channel ID which is taken by getImageById. The three last columns are the center, lower and upper mass of the peak.
> I = A.getImageById(62);
> vmin = min(I(:));
> vmax = max(I(:));
> imshow(I,[vmin,vmax])
