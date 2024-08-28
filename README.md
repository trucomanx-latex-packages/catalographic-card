# catalographic-card package


Creates a book catalographic card.

![Screenshot](screenshot.png)
## Install package
Put the catalographic-card.sty file in any of these locations

* Put the `catalographic-card.sty` file in the same path of main tex file, or.
* Execute the commmand:

	kpsewhich -var-value=TEXMFHOME

    and this returns the path of local tex files. By example, if returns 

	/home/username/texmf

    then, put the `catalographic-card.sty` file in the directory.

	/home/username/texmf/tex/latex/catalographic-card/catalographic-card.sty

## Load the package

To load the package use the next command in the preamble of main tex document.

	\usepackage{catalographic-card}



