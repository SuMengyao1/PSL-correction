The code is used to correct the distortion of CBED patterns induced by by Post-specimen lenses (PSL)

The code includes four python notebooks.

The first one “1_GetCenters” is to fit the center of the Bragg disks in the position averaged CBED pattern of reference data.

A corresponding code “1_RefineOvalCenters” can be used to refine the positions of centers.

The second one “2_FitZernikeModel” is used to fit the distortion field into Zernike Model at certain camera length.

The third one “3_CorrectEntireDataset” is used to correct all 4D-STEM data collected at the same camera length.
